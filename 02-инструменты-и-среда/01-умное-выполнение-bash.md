# Умное выполнение Bash (Intelligent Bash Tool Execution)

## Проблема

Безопасное и надёжное выполнение команд из агентов — сложная и подверженная ошибкам задача:

- **Требования PTY**: CLI, требующие TTY (агенты-кодеры, терминальные UI), не работают при прямом exec
- **Различия платформ**: Linux и macOS по-разному обрабатывают отсоединённые процессы и сигналы
- **Вопросы безопасности**: Произвольное выполнение команд требует рабочих процессов одобрения, обнаружения привилегированного режима (elevated mode)
- **Управление фоновыми процессами**: Долгоживущие процессы требуют отслеживания, агрегации вывода и очистки

Агентам нужна многорежимная стратегия выполнения, адаптирующаяся к требованиям команды при сохранении безопасности и надёжности.

## Решение

Многорежимное выполнение с адаптивным откатом: прямой exec -> PTY, с автоматическим выбором на основе требований команды и возможностей среды выполнения. Система корректно обрабатывает сбои PTY, управляет фоновыми процессами и предоставляет рабочие процессы одобрения с учётом безопасности.

**Основные концепции:**

- **Определение схемы инструмента**: Bash-команды вызываются через структурированные интерфейсы инструментов (MCP (Model Context Protocol — протокол для подключения инструментов к LLM), OpenAI Function Calling (механизм вызова функций через JSON-интерфейс)) с валидируемыми параметрами.
- **PTY в приоритете для TTY-команд**: Определяет, когда команде нужен псевдотерминал (агенты-кодеры, интерактивные CLI), и запускает через `node-pty`.
- **Плавный откат PTY**: Если запуск PTY не удался (модуль отсутствует, платформа не поддерживается), откатывается к прямому exec с предупреждением.
- **Платформо-зависимая обработка**: macOS требует отсоединённых процессов для корректной передачи сигналов; Linux работает в обоих режимах.
- **Режимы с учётом безопасности**: Обнаружение повышенного режима с рабочими процессами одобрения (deny, allowlist, full).
- **Реестр фоновых процессов**: Долгоживущие процессы отслеживаются с session ID, последними строками вывода (tail) и уведомлениями о завершении.
- **Обрезка вывода**: Применение лимитов `maxOutput` для предотвращения исчерпания памяти при процессах с обильным выводом.
- **Корректная передача сигналов**: SIGTERM/SIGKILL доставляются корректно дочерним процессам при таймауте или прерывании.

**Набросок реализации:**

```typescript
async function runExecProcess(opts: {
  command: string;
  workdir: string;
  env: Record<string, string>;
  usePty: boolean;
  timeoutSec: number;
  runInBackground?: boolean;
  maxOutput?: number;
}): Promise<ExecProcessHandle> {
  let child: ChildProcess | null = null;
  let pty: PtyHandle | null = null;
  const warnings: string[] = [];

  if (opts.usePty) {
    try {
      const { spawn } = await import("@lydell/node-pty");
      pty = spawn(shell, [opts.command], {
        cwd: opts.workdir,
        env: opts.env,
        cols: 120,
        rows: 30,
      });
    } catch (err) {
      // PTY недоступен; откат к прямому exec
      warnings.push(`PTY spawn failed (${err}); retrying without PTY.`);
      const { child: spawned } = await spawnWithFallback({
        argv: [shell, opts.command],
        options: { cwd: opts.workdir, env: opts.env },
        fallbacks: [{ label: "no-detach", options: { detached: false } }],
      });
      child = spawned;
    }
  } else {
    // Прямой exec без PTY
    const { child: spawned } = await spawnWithFallback({
      argv: [shell, opts.command],
      options: { cwd: opts.workdir, env: opts.env, detached: platform !== "win32" },
      fallbacks: [{ label: "no-detach", options: { detached: false } }],
    });
    child = spawned;
  }

  // Регистрация сессии для отслеживания
  const session = {
    id: createSessionSlug(),
    command: opts.command,
    pid: child?.pid ?? pty?.pid,
    aggregated: "",
    tail: "",
    exited: false,
  };
  addSession(session);

  // Обработка таймаута с SIGKILL
  if (opts.timeoutSec > 0) {
    setTimeout(() => {
      if (!session.exited) {
        killSession(session);  // SIGTERM, затем SIGKILL
      }
    }, opts.timeoutSec * 1000);
  }

  return { session, promise /* разрешается при завершении */ };
}
```

**Откат запуска для различий платформ:**

```typescript
async function spawnWithFallback(params: {
  argv: string[];
  options: ChildProcess.SpawnOptions;
  fallbacks: Array<{ label: string; options: Partial<ChildProcess.SpawnOptions> }>;
}): Promise<{ child: ChildProcess }> {
  try {
    return { child: spawn(...params.argv, params.options) };
  } catch (err) {
    for (const fallback of params.fallbacks) {
      try {
        const mergedOptions = { ...params.options, ...fallback.options };
        const child = spawn(...params.argv, mergedOptions);
        // Предупреждение об откате
        logWarn(`spawn failed (${err}); retrying with ${fallback.label}.`);
        return { child };
      } catch {
        continue;
      }
    }
    throw err;
  }
}
```

**Выполнение с учётом безопасности и одобрением:**

```typescript
async function executeWithApproval(params: {
  command: string;
  security: "deny" | "allowlist" | "full";
  ask: "off" | "on-miss" | "always";
  agentId: string;
}): Promise<ExecResult> {
  const approvals = resolveExecApprovals(params.agentId, {
    security: params.security,
    ask: params.ask,
  });

  const allowlistEval = evaluateShellAllowlist({
    command: params.command,
    allowlist: approvals.allowlist,
    safeBins: approvals.safeBins,
  });

  const requiresAsk = requiresExecApproval({
    ask: params.ask,
    security: params.security,
    analysisOk: allowlistEval.analysisOk,
    allowlistSatisfied: allowlistEval.allowlistSatisfied,
  });

  if (requiresAsk) {
    const approvalId = crypto.randomUUID();
    // Запрос одобрения через шлюз; ожидание решения
    const decision = await requestApproval(approvalId, params.command);
    if (decision === "deny") {
      throw new Error("exec denied: user rejected");
    }
  }

  // Выполнение команды
  return runExecProcess(params);
}
```

**Управление фоновыми процессами:**

```typescript
type ProcessSession = {
  id: string;
  command: string;
  pid?: number;
  aggregated: string;
  tail: string;
  exited: boolean;
  exitCode?: number | null;
  exitSignal?: NodeJS.Signals | null;
  backgrounded: boolean;
};

const sessions = new Map<string, ProcessSession>();

function addSession(session: ProcessSession) {
  sessions.set(session.id, session);
}

function markBackgrounded(session: ProcessSession) {
  session.backgrounded = true;
}

function killSession(session: ProcessSession) {
  if (session.child) {
    session.child.kill("SIGTERM");
    // Откат к SIGKILL после периода ожидания
    setTimeout(() => {
      if (!session.exited) {
        session.child?.kill("SIGKILL");
        markExited(session, null, "SIGKILL", "failed");
      }
    }, 1000);
  }
}
```

## Как использовать

1. **Определение требований TTY**: Проверьте, является ли команда CLI, требующим TTY (агент-кодер, интерактивный инструмент), и установите `usePty: true`.
2. **Обработка сбоев PTY**: Оберните запуск PTY в try-catch и откатитесь к прямому exec с соответствующими предупреждениями.
3. **Настройка режимов безопасности**: Установите уровень безопасности по умолчанию (`deny`, `allowlist`, `full`) и поведение одобрения (`off`, `on-miss`, `always`).
4. **Регистрация фоновых процессов**: Добавьте сессии в реестр для отслеживания, опроса и очистки.
5. **Корректная передача сигналов**: Используйте SIGTERM, затем SIGKILL для плавного завершения, и учитывайте платформо-зависимое поведение отсоединённых процессов.
6. **Агрегация вывода**: Собирайте stdout/stderr в `aggregated` и поддерживайте `tail` для уведомлений пользователя.
7. **Применение лимитов вывода**: Установите пороги `maxOutput` для предотвращения исчерпания памяти при процессах с обильным выводом.

**Подводные камни:**

- **Отсутствие модуля PTY**: `node-pty` может быть недоступен во всех средах; всегда предусматривайте откат.
- **Различия в обработке сигналов**: Отсоединённые процессы на macOS не получают сигналы; используйте группы процессов или альтернативные способы сигнализации.
- **Зомби-процессы**: Всегда обрабатывайте событие `"close"` и очищайте записи реестра сессий.
- **Обрезка вывода**: Большие объёмы вывода могут переполнить память; применяйте лимиты `maxOutput` и обрезайте средние секции.

## Компромиссы

**Плюсы:**

- **Поддержка TTY**: Режим PTY позволяет использовать инструменты, требующие TTY, которые иначе не работали бы.
- **Плавная деградация**: Откат к прямому exec при недоступности PTY.
- **Уровни безопасности**: Несколько режимов (deny, allowlist, full) обеспечивают гибкие политики безопасности.
- **Отслеживание фоновых процессов**: Реестр процессов позволяет управлять долгоживущими задачами и очисткой.
- **Учёт платформы**: Обрабатывает различия macOS/Linux в передаче сигналов.

**Минусы/Особенности:**

- **Зависимость от PTY**: Требует нативный модуль `node-pty`, который может не скомпилироваться в некоторых средах.
- **Сложность**: Многорежимное выполнение увеличивает сложность кода и поверхность тестирования.
- **Буферизация вывода**: Агрегация всего вывода в памяти может исчерпать RAM для долгоживущих процессов с обильным выводом.
- **Ограничения сигналов**: Отсоединённые процессы на macOS не получают сигналы; требуются обходные решения.

## Ссылки

- [Clawdbot bash-tools.exec.ts](https://github.com/clawdbot/clawdbot/blob/main/src/agents/bash-tools.exec.ts) - Execution modes
- [Clawdbot bash-tools.process.ts](https://github.com/clawdbot/clawdbot/blob/main/src/agents/bash-tools.process.ts) - Process management
- [Clawdbot bash-process-registry.ts](https://github.com/clawdbot/clawdbot/blob/main/src/agents/bash-process-registry.ts) - Background registry
- [Claude Code](https://claude.ai/code) - Tool-mediated bash execution with `run_in_background` support
- [Model Context Protocol](https://modelcontextprotocol.io) - Structured tool definition standard
- Связанный паттерн: [Virtual Machine Operator Agent](20-агент-оператор-виртуальной-машины.md) для паттернов удалённого выполнения

---
[Вернуться к оглавлению](../README.md) | [02/23](02-контекстуализация-shell-команд.md) →
