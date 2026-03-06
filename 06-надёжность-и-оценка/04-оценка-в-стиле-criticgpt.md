# Оценка в стиле CriticGPT (CriticGPT-Style Code Review)

## Проблема

По мере того как код, генерируемый ИИ, становится более сложным, человеческим ревьюерам всё труднее обнаруживать тонкие баги, проблемы безопасности или недостатки качества. Традиционные процессы код-ревью могут пропускать проблемы в ИИ-генерированном коде, потому что:

- Объём генерируемого кода может перегрузить человеческих ревьюеров
- Тонкие баги могут выглядеть корректными на первый взгляд
- Уязвимости безопасности могут быть неочевидными
- Нарушения стиля и лучших практик могут быть непоследовательными

## Решение

Развернуть специализированные ИИ-модели, обученные именно для критики и оценки кода. Этот подход основан на RLAIF (Reinforcement Learning from AI Feedback — обучение с подкреплением на основе обратной связи от ИИ), которое обеспечивает снижение стоимости примерно в 100 раз по сравнению с аннотированием только людьми. Эти модели выступают автоматическими код-ревьюерами, способными:

1. **Находить баги**, которые человеческие ревьюеры могут пропустить
2. **Обнаруживать уязвимости безопасности** в сгенерированном коде
3. **Предлагать улучшения** качества и эффективности кода
4. **Верифицировать корректность** реализованных решений
5. **Проверять соответствие** стандартам кодирования и лучшим практикам

Модель-критик работает совместно с моделями генерации кода, обеспечивая дополнительный уровень контроля качества до того, как код попадёт на ревью человеком или в продакшн.

## Пример

```python
class CriticGPTReviewer:
    def __init__(self, critic_model, severity_threshold=0.7):
        self.critic = critic_model
        self.severity_threshold = severity_threshold

    def review_code(self, code, context=None, language="python"):
        """Комплексное код-ревью с использованием специализированной модели-критика"""

        reviews = {
            'bugs': self.check_for_bugs(code, context, language),
            'security': self.security_audit(code, language),
            'quality': self.quality_review(code, language),
            'performance': self.performance_analysis(code, language),
            'best_practices': self.best_practices_check(code, language)
        }

        # Агрегация результатов
        all_issues = []
        for category, findings in reviews.items():
            for issue in findings:
                issue['category'] = category
                all_issues.append(issue)

        # Сортировка по серьёзности
        all_issues.sort(key=lambda x: x['severity'], reverse=True)

        return {
            'issues': all_issues,
            'summary': self.generate_summary(all_issues),
            'recommended_action': self.recommend_action(all_issues)
        }

    def check_for_bugs(self, code, context, language):
        prompt = f"""
        Review this {language} code for bugs:

        Context: {context or 'General purpose code'}

        Code:
        ```{language}
        {code}
        ```

        Identify any bugs including:

- Logic errors
        - Off-by-one errors
        - Null/undefined reference errors
        - Type mismatches
        - Resource leaks
        - Race conditions
        - Edge case handling

        For each bug found, provide:
        1. Line number(s)
        2. Description of the bug
        3. Severity (0-1)
        4. Suggested fix
        """

        response = self.critic.analyze(prompt)
        return self.parse_bug_findings(response)

    def security_audit(self, code, language):
        prompt = f"""
        Perform security analysis on this {language} code:

        ```{language}
        {code}
        ```

        Check for vulnerabilities including:

- SQL injection
        - XSS vulnerabilities
        - Command injection
        - Path traversal
        - Insecure cryptography
        - Hardcoded secrets
        - Authentication/authorization issues
        - Input validation problems

        Report format: [line, vulnerability type, severity, fix]
        """

        response = self.critic.analyze(prompt)
        return self.parse_security_findings(response)

    def quality_review(self, code, language):
        prompt = f"""
        Review code quality for this {language} code:

        ```{language}
        {code}
        ```

        Evaluate:

- Code clarity and readability
        - Function/variable naming
        - Code organization
        - Documentation completeness
        - DRY principle violations
        - Coupling and cohesion
        - Error handling quality
        """

        response = self.critic.analyze(prompt)
        return self.parse_quality_findings(response)

    def suggest_fixes(self, code, issue):
        """Генерация конкретного исправления для найденной проблемы"""
        prompt = f"""
        Code with issue:
        ```
        {code}
        ```

        Issue: {issue['description']}
        Location: Line {issue['line']}

        Provide a corrected version of the relevant code section.
        """

        return self.critic.generate(prompt)

class IntegratedCodeGeneration:
    """Пример интеграции критика с генерацией кода"""

    def __init__(self, generator, critic):
        self.generator = generator
        self.critic = CriticGPTReviewer(critic)

    def generate_and_review(self, task_description, max_iterations=3):
        # Начальная генерация
        code = self.generator.generate_code(task_description)

        for i in range(max_iterations):
            # Ревью сгенерированного кода
            review = self.critic.review_code(
                code,
                context=task_description
            )

            # Если нет критических проблем — завершаем
            critical_issues = [
                issue for issue in review['issues']
                if issue['severity'] > 0.8
            ]

            if not critical_issues:
                break

            # Иначе перегенерируем с обратной связью
            feedback = self.format_feedback(critical_issues)
            refinement_prompt = f"""
            Original task: {task_description}

            Generated code has these issues:
            {feedback}

            Generate improved code addressing these issues:
            """

            code = self.generator.generate_code(refinement_prompt)

        return {
            'code': code,
            'final_review': review,
            'iterations': i + 1
        }
```

```mermaid
sequenceDiagram
    participant User as Пользователь
    participant Generator as Генератор кода
    participant Critic as CriticGPT
    participant Human as Человек-ревьюер

    User->>Generator: Запрос кода для задачи
    Generator->>Generator: Генерация начального кода
    Generator->>Critic: Отправка кода на ревью

    loop Пока код не пройдёт проверку или не достигнут максимум итераций
        Critic->>Critic: Анализ на баги
        Critic->>Critic: Аудит безопасности
        Critic->>Critic: Ревью качества
        Critic->>Generator: Возврат найденных проблем

        alt Найдены критические проблемы
            Generator->>Generator: Уточнение кода на основе обратной связи
            Generator->>Critic: Отправка исправленного кода
        else Нет критических проблем
            Generator->>Human: Представление кода с результатами ревью
        end
    end

    Human->>User: Утверждение/модификация финального кода
```

## Преимущества

- **Находит больше багов**: Специализированное обучение помогает выявлять тонкие проблемы
- **Последовательность ревью**: Нет усталости или невнимательности, как у человеческих ревьюеров
- **Быстрая обратная связь**: Практически мгновенное ревью сгенерированного кода
- **Инструмент обучения**: Помогает разработчикам понять потенциальные проблемы
- **Снижение рисков безопасности**: Проактивное обнаружение уязвимостей

## Компромиссы

**Плюсы:**
- Масштабируемый процесс код-ревью
- Последовательные стандарты качества
- Раннее обнаружение проблем в процессе разработки
- Может ревьюить код 24/7 без перерывов
- Улучшается со временем при дополнительном обучении

**Минусы:**
- Возможны ложные срабатывания, требующие проверки человеком
- Обучение специализированных моделей-критиков ресурсоёмко
- Не способен понять полный бизнес-контекст, как человек
- Может пропустить новые типы уязвимостей
- Требует интеграции в существующие рабочие процессы
- Риск сговора оценщик-модель в циклах самокритики (смягчается якорными наборами и состязательными примерами)

## Как использовать

- Используйте для автоматизированных рабочих процессов код-ревью с большим объёмом коммитов
- Развёртывайте в CI/CD пайплайнах для предкоммитных проверок качества
- Применяйте к критичному с точки зрения безопасности коду, требующему обнаружения уязвимостей
- Интегрируйте через git-вебхуки (GitHub, GitLab) для событийного ревью
- Используйте 3-4 итерации циклов критики-уточнения для сложных изменений
- Снижайте риски коллапса: разделяйте промпты оценки/генерации, сравнивайте с якорными наборами, аннотированными людьми

## Ссылки

- [OpenAI's CriticGPT Announcement (July 2024)](https://openai.com/research/criticgpt)
- [Constitutional AI: Harmlessness from AI Feedback (Anthropic, 2022)](https://arxiv.org/abs/2212.08073) - RLAIF foundation with 100x cost reduction vs human annotation
- [Self-Taught Evaluators (Meta AI, 2024)](https://arxiv.org/abs/2408.02666) - Bootstrap critic models from synthetic data
- [Evaluating LLMs for Code Review (2025)](https://arxiv.org/abs/2505.20206) - GPT-4o: 68.50% classification accuracy with context

---
← [03/18](03-оценка-workflow-с-моками.md) | [05/18](05-кэширование-и-воспроизведение-действий.md) →
