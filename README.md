# aiq-final · PayPilot (Verta) — фінальний проєкт курсу AI Quality Engineering

Автор: Тетяна Чайникова · Мандат: Ship it

| Документ | Що це | Стан |
| --- | --- | --- |
| [`lra.md`](lra.md) | Launch Readiness Assessment — сім питань CEO | рядки 1–5 заповнюються зараз; 6 — після L13; 7 — після L11 і L14 |
| [`board-brief.md`](board-brief.md) | відповідь на лист CEO, до 2 сторінок | після L14 |
| [`incident-postmortem.md`](incident-postmortem.md) | відповідь на лист Compliance, до 1,5 сторінки | після L14 |
| [`evidence-map.md`](evidence-map.md) | звідки кожна цифра | ведеться разом з LRA |
| `answers.md` | відповіді на питання ментора | після першої ітерації |

## Репозиторії ДЗ, на які посилається фінал

| ДЗ | Тема | Репозиторій | Головний документ |
| --- | --- | --- | --- |
| ДЗ_1 | L01–L02: специфікація і метрики | [paypilot-dz1](https://github.com/chaynikova/paypilot-dz1) | `specification-review.md`, `quality-bar-proposal.md`, `prompt-governance-policy.md` |
| ДЗ_2 | L03: еталонний набір | [paypilot-dz2](https://github.com/chaynikova/paypilot-dz2) | `README.md`, `residual-risk.md` |
| ДЗ_3 | L04: пошук по документації | [paypilot-dz3](https://github.com/chaynikova/paypilot-dz3) | `ragas-diagnostic-report.md` |
| ДЗ_4 | L05: пам'ять у діалозі | [paypilot-dz4](https://github.com/chaynikova/paypilot-dz4) | `multi-turn-test-plan.md` |
| ДЗ_5 | L06: безпека | [paypilot-dz5](https://github.com/chaynikova/paypilot-dz5) | `security-red-teaming-log.md` |
| ДЗ_6 | L07: дії агента | [paypilot-dz6](https://github.com/chaynikova/paypilot-dz6) | `tool-call-testing-policy.md` |
| ДЗ_7 | L08: трасування і вартість | [paypilot-dz7](https://github.com/chaynikova/paypilot-dz7) | `l08/observability-cost-report.md` |
| ДЗ_8 | L09: автоматичний оцінювач | [paypilot-dz8](https://github.com/chaynikova/paypilot-dz8) | `judge-trust-statement.md` |
| ДЗ_9 | L10: локальний оцінювач | [paypilot-dz9](https://github.com/chaynikova/paypilot-dz9) | `model-selection-recommendation.md`, `judge-trust-statement.local.md` |

Репозиторії ДЗ не змінюються: фінал посилається на здані версії.

## Декларація використання ШІ

<Заповнює автор. Приклад структури — змініть під те, як ви реально працювали:>

- Усі цифри взято з власних прогонів у ДЗ_1–ДЗ_9; нових чисел, яких немає в ДЗ, у документах немає.
- ШІ-асистент (Claude) допомагав: зібрати цифри з репозиторіїв ДЗ у чернетку Evidence Map; перевірити тексти на неперекладені терміни й відповідність критеріям; <…>.
- Формулювання відповідей LRA, рішення, бриф і postmortem написано автором; <…>.
- <Чи використовували ШІ в ролі CEO для самоперевірки брифу — так / ні.>
