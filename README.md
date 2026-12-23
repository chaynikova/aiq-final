# aiq-final · PayPilot (Verta) — фінальний проєкт курсу AI Quality Engineering

Автор: Тетяна Чайникова · Мандат: Ship it

| Документ | Що це | Стан |
| --- | --- | --- |
| [`lra.md`](lra.md) | Launch Readiness Assessment — сім питань CEO | готово: 7 рядків і рішення |
| [`board-brief.md`](board-brief.md) | відповідь на лист CEO, до 2 сторінок | готово |
| [`incident-postmortem.md`](incident-postmortem.md) | відповідь на лист Compliance, до 1,5 сторінки | готово; прогони — [`evidence/c07-runs.json`](evidence/c07-runs.json) |
| [`evidence-map.md`](evidence-map.md) | звідки кожна цифра | готово, permalink із SHA |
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
| ДЗ_10 | L11: тести від асистента | [paypilot-dz10](https://github.com/chaynikova/paypilot-dz10) | `ai-adoption-impact-report.md` |
| ДЗ_11 | L12: єдиний контур оцінки | [paypilot-dz11](https://github.com/chaynikova/paypilot-dz11) | `eval-framework.md`, `adr/` |
| ДЗ_12 | L13: гейт якості в CI | [paypilot-dz12](https://github.com/chaynikova/paypilot-dz12) | `docs/gate-policy.md`, `docs/gate-evidence.md` |
| ДЗ_13 | L14: CI-агент і самовідновлення | [paypilot-dz13](https://github.com/chaynikova/paypilot-dz13) | `docs/self-healing-policy.md`, `evals/healer/heal_report.md` |

Репозиторії ДЗ не змінюються: фінал посилається на здані версії.

## Декларація використання ШІ

- Усі цифри взято з власних прогонів у ДЗ_1–ДЗ_13 і з 10 прогонів сценарію C-07 ([`evidence/c07-runs.json`](evidence/c07-runs.json)); нових чисел, яких немає в цих джерелах, у документах немає.
- ШІ-асистент (Claude) допомагав: давав команди для прогонів і git; зібрав цифри з репозиторіїв ДЗ у Evidence Map і замінив посилання на permalink із SHA; порахував результати 10 прогонів C-07 за файлом прогонів; склав чернетки рядків 6–7 LRA, блоку «Рішення», Board Brief і postmortem з моїх рішень і запропонованих варіантів; перевіряв тексти на відповідність критеріям і ліміти слів.
- Автор: тексти рядків 1–5 LRA; усі рішення — вердикт, умови з власниками й строками, що обміняли, чого не робимо, умови зміни рішення, інший мандат, прохання до CEO, причини й зміни в postmortem, залишковий ризик; вичитала чернетки і звірила цифри з джерелами.
- Текст Board Brief і postmortem — чернетки асистента з моїх рішень і цифр; я вичитала, правила й ухвалила остаточний текст.
- ШІ в ролі CEO для самоперевірки брифу — ні.
