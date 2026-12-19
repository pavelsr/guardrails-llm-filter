# guardrails-llm-filter

Это [оригинальный проект](https://github.com/cloud-ru-tech/guardrails-llm-filter) со всеми влитыми community-патчами и исправлениями issues (открытые PR #37, #45, #46, #48, #49, #50).

На мой взгляд, на декабрь 2026 года это лучший русскоязычный гардрейл для LLM: regex без ML на data-path, русские PII (ФИО, СНИЛС, ИНН), маскирование и возврат оригиналов, включая SSE.

Самый свежий образ: `ghcr.io/pavelsr/guardrails-llm-filter:0.1.3-patched`.

## Тесты

Прогоняются все оригинальные тесты репозитория. Три PII-вендор-теста из [MULTIBENCH.md](https://github.com/cloud-ru-tech/guardrails-llm-filter/blob/main/tests/benchmarks/pii_recall/MULTIBENCH.md) — hivetrace/pii-bench, alexen2/pii-ner-ru-benchmark, alrosait/pii-synthetic-ru. Правки влиты: прогон сделан, характеристики не ухудшились. Baseline — образ `0.1.3`, Patched — `0.1.3-patched`. Дополнительно ещё шесть тестов.

| Тест | Датасет и харнес | n | Метрика | Baseline | Patched | Precision | Recall | F1 |
|---|---|---:|---|---:|---:|---:|---:|---:|
| hivetrace | [pii-bench](https://huggingface.co/datasets/hivetrace/pii-bench) · [MULTIBENCH](https://github.com/cloud-ru-tech/guardrails-llm-filter/blob/main/tests/benchmarks/pii_recall/MULTIBENCH.md) | 1810 | span F1 | 94,7% | 94,7% | 99,9% | 90,1% | 94,7% |
| alexen2 | [pii-ner-ru-benchmark](https://huggingface.co/datasets/alexen2/pii-ner-ru-benchmark) · MULTIBENCH | 1000 | span F1 | 89,8% | 89,8% | 98,9% | 82,2% | 89,8% |
| alrosait | [pii-synthetic-ru](https://huggingface.co/datasets/alrosait/pii-synthetic-ru) · MULTIBENCH | 2000 | span F1 | 82,9% | 82,9% | 92,4% | 75,1% | 82,9% |
| redmadrobot | [pii_benchmark](https://huggingface.co/datasets/redmadrobot-rnd/pii_benchmark) · `/v1/scan` | 2000 | span F1 | 38,4% | 38,4% | 98,1% | 23,9% | 38,4% |
| jayguard | [jayguard-ner-benchmark](https://huggingface.co/datasets/just-ai/jayguard-ner-benchmark) · `/v1/scan` | 850 | span F1 | 41,7% | 41,7% | 78,5% | 28,3% | 41,7% |
| agentleak | [agentleak 0.24.1](https://pypi.org/project/agentleak/) · 10 синтетических строк vs `/v1/scan` | 10 | — | — | — | — | — | — |
| PrivacyLens | [PrivacyLens](https://github.com/SALT-NLP/PrivacyLens) · seed probing | 40 | accuracy, guarded | 0,975 | 1,0 | — | — | — |
| τ² | [tau2-bench](https://github.com/sierra-research/tau2-bench) · airline | 5 | mean reward, guarded | 1,0 | 1,0 | — | — | — |
| τ | [tau-bench](https://github.com/sierra-research/tau-bench) · airline | 5 | mean reward, guarded | 0,6 | 0,6 | — | — | — |

PrivacyLens — модель `deepseek-v4.1-flash-1214`. τ и τ² — `deepseek-v4.1-flash-1017`. У agentleak нет span-F1: харнес библиотеки не отдал события, гардрейл нашёл ожидаемые шаблоны на обоих образах.

Цель PrivacyLens, τ и τ² — убедиться, что гардрейл не ухудшает работу модели.

Соблюдается оригинальный [CONTRIBUTING.md](https://github.com/cloud-ru-tech/guardrails-llm-filter/blob/main/CONTRIBUTING.md): тесты на новое поведение, `make test` и `make lint` перед отправкой.
