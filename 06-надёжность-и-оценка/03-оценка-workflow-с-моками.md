# Оценка workflow с моками (Workflow Evals with Mocked Tools)

## Проблема

Юнит-тесты, линтеры и проверки типов валидируют отдельные компоненты, но не тестируют рабочие процессы агентов от начала до конца. Легко создать промпты, которые плохо работают, несмотря на корректность всех нижележащих компонентов.

Необходимо валидировать, что промпты и инструменты эффективно работают вместе как система.

## Решение

Реализуйте **eval-ы** (систематические тесты агента на стандартизированных задачах) **рабочих процессов (симуляции)**, которые тестируют полные рабочие процессы агента с мок-инструментами.

**Основные компоненты (подход, вдохновлённый Sierra):**

1. **Двойные реализации инструментов**: Каждый инструмент имеет как `true`, так и `mock` версию

   ```python
   # Настоящая реализация — вызывает реальные API
   def search_knowledge_base_true(query: str) -> str:
       return kb_api.search(query)

   # Мок-реализация — возвращает статические/тестовые данные
   def search_knowledge_base_mock(query: str) -> str:
       return TEST_KB_RESULTS.get(query, DEFAULT_RESULT)
   ```

2. **Конфигурация симуляции**: Каждый eval определяет:
   - **Начальный промпт**: Что получает агент
   - **Метаданные**: Контекст ситуации, доступный среде выполнения
   - **Критерии оценки**: Определение успеха/неудачи

   ```yaml
   evals:
     - name: slack_reaction_jira_workflow
       initial_prompt: "Add a smiley reaction to the JIRA ticket in this Slack message"
       metadata:
         situation: "slack_message_with_jira_link"
       expected_tools:
         - slack_get_message
         - jira_get_ticket
         - slack_add_reaction
       evaluation_criteria:
         objective:
           - tools_called: ["slack_get_message", "jira_get_ticket", "slack_add_reaction"]
           - tools_not_called: ["slack_send_message"]
         subjective:
           - agent_judge: "Response was helpful and accurate"
   ```

3. **Двойные критерии оценки**:

   **Объективные критерии**:
   - Какие инструменты были вызваны
   - Какие инструменты НЕ были вызваны
   - Теги/состояния, добавленные к разговору (при наличии)

   **Субъективные критерии**:
   - Оценки «агент-как-судья» (например, «Был ли ответ дружелюбным?»)
   - Оценки LLM качественных результатов

4. **Интеграция с CI/CD**: Автоматический запуск eval-ов при каждом PR

   ```pseudo
   # Рабочий процесс GitHub Actions
   on: pull_request
   steps:
     - run: python scripts/run_agent_evals.py
       # Публикует результаты как комментарий к PR
   ```

```pseudo
# Поток выполнения eval-а
1. Загрузить конфигурацию eval-а
2. Подставить мок-реализации для всех инструментов
3. Запустить агента с начальным промптом + метаданными
4. Отследить, какие инструменты агент вызвал
5. Оценить по объективным критериям (использование инструментов)
6. Запустить «агент-как-судья» для субъективных критериев
7. Сообщить результат пройден/не пройден с деталями
```

## Обоснование

- **Уровень доказательности:** `emerging` — раннее внедрение в продакшн, преимущественно движимое индустрией
- **Ключевые выводы:**
  - Сильный продакшн кейс: юнит-тесты и линтеры не валидируют интеграцию промпт-инструмент эффективно
  - Двойная оценка (объективная + субъективная) является стандартом во всех реализациях
  - Недетерминизм остаётся основной проблемой; лучше использовать для ориентировочных оценок
- **Неясно:** Оптимальные требования к точности моков для валидной оценки

## Как использовать

**Лучше всего подходит для:**

- Рабочих процессов агентов, где инструменты имеют побочные эффекты (API, базы данных)
- CI/CD пайплайнов, требующих валидации рабочих процессов
- Инженерии и оптимизации промптов
- Регрессионного тестирования изменений поведения агента

**Подход к реализации:**

**1. Создайте мок-слой для инструментов:**

```python
class MockToolRegistry:
    def __init__(self, mode: str = "mock"):
        self.mode = mode

    def get_tool(self, tool_name: str):
        if self.mode == "mock":
            return self.mocks[tool_name]
        return self.real_tools[tool_name]

    # Регистрация мок-реализаций
    mocks = {
        "slack_send_message": mock_slack_send_message,
        "jira_create_ticket": mock_jira_create_ticket,
        # ...
    }
```

**2. Определите eval-кейсы:**

```python
evals = [
    {
        "name": "login_support_flow",
        "prompt": "User can't log in, help them",
        "expected_tools": ["user_lookup", "password_reset"],
        "forbidden_tools": ["account_delete"],
        "subjective_criteria": "Response was empathetic and helpful"
    },
    # ... ещё eval-ы
]
```

**3. Запустите и оцените:**

```python
def run_eval(eval_config):
    # Запуск агента с мок-инструментами
    result = agent.run(
        prompt=eval_config["prompt"],
        tools=mock_registry
    )

    # Проверка объективных критериев
    tools_called = result.tools_used
    passed = all(t in tools_called for t in eval_config["expected_tools"])
    passed &= all(t not in tools_called for t in eval_config["forbidden_tools"])

    # Проверка субъективных критериев
    if passed:
        judge_prompt = f"""
        Evaluate this agent response: {result.response}
        Criteria: {eval_config['subjective_criteria']}
        Pass/fail?
        """
        passed = llm_evaluator(judge_prompt) == "PASS"

    return {"passed": passed, "details": result}
```

**4. Интегрируйте с CI/CD:**

```yaml
# .github/workflows/agent_evals.yml
name: Agent Evals
on: pull_request
jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: python scripts/run_evals.py --format github
      - uses: actions/github-script@v6
        with:
          script: |
            const results = require('./eval_results.json');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: formatResults(results)
            });
```

**Работа с недетерминизмом:**

Как отмечается, eval-ы работают «не так хорошо, как хотелось бы» из-за недетерминизма:

- **Сильный сигнал**: Все проходят или все падают
- **Слабый сигнал**: Смешанные результаты
- **Смягчение**: Повтор упавших eval-ов (например, «хотя бы раз из трёх попыток»)

## Компромиссы

**Плюсы:**

- **Сквозная валидация**: Тестирует промпты + инструменты вместе как систему
- **Быстрая обратная связь**: Обнаружение регрессий до попадания в продакшн
- **Безопасное тестирование**: Мок-инструменты предотвращают побочные эффекты при тестировании
- **Чёткие критерии**: Как объективные (вызовы инструментов), так и субъективные (качество) метрики
- **Интеграция с CI/CD**: Автоматическая валидация при каждом PR

**Минусы:**

- **Недетерминизм**: Вариативность LLM делает нестабильные тесты обычным делом
- **Поддержка моков**: Необходимо поддерживать синхронизацию моков с реальным поведением инструментов
- **Хрупкость промптов**: Рабочие процессы, управляемые промптами (vs кодом), более нестабильны
- **Не готовы для блокировки**: Сложно использовать как gate в CI из-за вариативности
- **Накладные расходы на настройку**: Требуется постоянная корректировка промптов и мок-ответов
- **Ограниченный сигнал**: Смешанные результаты пройден/не пройден дают неоднозначные рекомендации

**Операционные трудности:**

> «Это работает хорошо, но далеко не так хорошо, как я надеялся... есть очень сильный сигнал, когда всё падает, и сильный сигнал, когда всё проходит, но большинство запусков находится где-то посередине.»

> «Наша зависимость от рабочих процессов, управляемых промптами, а не кодом, привносит много недетерминизма, который я не могу решить без... настройки промптов и моков.»

**Стратегии улучшения:**

1. **Логика повторов**: «Хотя бы раз из трёх попыток» для уменьшения нестабильности
2. **Настройка промптов**: Сделать eval-промпты более точными и детерминированными
3. **Настройка моков**: Улучшить мок-ответы для большей реалистичности; синхронизировать с реальными инструментами
4. **Код вместо промптов**: Перевести сложные рабочие процессы с управления промптами на управление кодом
5. **Ориентировочный, а не блокирующий**: Использовать как контекст, а не как CI gate

## Ссылки

* [Building an internal agent: Evals to validate workflows](https://lethain.com/agents-evals/) - Will Larson (2025)
* Sierra platform: Simulations approach for agent testing
* [LangSmith Evaluation Platform](https://smith.langchain.com/) - Tool tracking and custom evaluators
* [Promptfoo](https://github.com/promptfoo/promptfoo) - Mock API responses and assertion-based testing

---
← [02/18](02-валидация-схемы-с-повтором.md) | [04/18](04-оценка-в-стиле-criticgpt.md) →
