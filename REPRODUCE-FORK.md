# REPRODUCE-FORK

Этот файл вдохновлён [patches/series](https://github.com/ungoogled-software/ungoogled-chromium/blob/master/patches/series) проекта ungoogled-chromium: там порядок патчей задан явным списком, здесь тем же способом задан порядок сборки ветки `patched`.

Ветка собрана из upstream `cloud-ru-tech/guardrails-llm-filter` на коммите `15d75b4c803044b91edec6dc04e1a756d88e72da` (`main`, тег `v0.1.3`). Открытые PR влиты по одному: сначала #37, затем остальные по дате создания. Закрытые PR не входят. Коммит документации идёт последним.

Хеши коммитов при повторе не совпадут. Совпадает дерево файлов: `git rev-parse 'HEAD^{tree}'`.

Ни один конфликт не закрывался через `ours` или `theirs`: в каждом оставляли обе стороны. При squash `ours` — уже собранный `patched`, `theirs` — вливаемый PR.

## Кратко

```bash
gh auth login
gh repo fork cloud-ru-tech/guardrails-llm-filter --clone
cd guardrails-llm-filter
git fetch upstream
git switch -c patched 15d75b4c803044b91edec6dc04e1a756d88e72da

git fetch upstream pull/37/head:pr-37
git fetch upstream pull/45/head:pr-45
git fetch upstream pull/46/head:pr-46
git fetch upstream pull/48/head:pr-48
git fetch upstream pull/49/head:pr-49
git fetch upstream pull/50/head:pr-50

git merge --squash pr-37
# конфликта нет
git commit -m "Apply upstream PR #37 (https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/37)"

git merge --squash pr-45
# CONFLICT: docs/configuration/README.md
# не ours и не theirs: строка GRPC_MAX_MESSAGE_BYTES из pr-45,
# строки UPSTREAM_REQUIRED и UPSTREAM_BASE_URL из patched
git add docs/configuration/README.md
git commit -m "Apply upstream PR #45 (https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/45)"

git merge --squash pr-46
# CONFLICT: CHANGELOG.md internal/config/config.go internal/config/config_test.go internal/metrics/metrics.go
# не ours и не theirs: в каждом файле оставлены оба блока,
# сначала текст patched, затем текст pr-46;
# в metrics.go сначала функции pr-46, затем ObservePipelineDuration из patched
git add CHANGELOG.md internal/config/config.go internal/config/config_test.go internal/metrics/metrics.go
git commit -m "Apply upstream PR #46 (https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/46)"

git merge --squash pr-48
# CONFLICT: CHANGELOG.md pkg/llmutils/responses/extract.go
# pkg/llmutils/responses/extract_test.go pkg/llmutils/tools.go pkg/llmutils/tools_test.go
# squash отброшен: #48 почти целиком повторяет уже влитый #37
git reset --hard HEAD
git cherry-pick 056bbcf1279ed9c8eb442ef26d2e5ef723bdc464
# конфликта нет, взят только коммит с дельтой server_description
git commit --amend -m "Apply upstream PR #48 (https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/48)"

git merge --squash pr-49
# CONFLICT: README.md docs/configuration/README.md internal/app/app.go
# internal/config/config.go internal/config/config_test.go
# не ours и не theirs: оставлены поля и проверки обеих сторон;
# в app.go условие gatewaySrv != nil из pr-49 и лог scan-only из patched
git add README.md docs/configuration/README.md internal/app/app.go internal/config/config.go internal/config/config_test.go
git commit -m "Apply upstream PR #49 (https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/49)"

git merge --squash pr-50
# CONFLICT: CHANGELOG.md internal/sseproc/common/eventframe.go internal/sseproc/common/eventframe_test.go
# не ours и не theirs: в changelog оба пункта;
# в парсере имя fieldSpace из patched, комментарий про Qwen и Kimi;
# в тесте оба кейса patched и кейс Kimi из pr-50
git add CHANGELOG.md internal/sseproc/common/eventframe.go internal/sseproc/common/eventframe_test.go
git commit -m "Apply upstream PR #50 (https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/50)"

git switch -c patched-docs
# README.md заменён текстом текущего patched, 29 строк; конфликта нет
git add README.md
git commit -m "docs: describe patched fork, image, and benchmark table"
git switch patched
git merge --ff-only patched-docs
git push -u origin patched patched-docs
```

## Полная инструкция

Нужны только `git` и `gh`.

| Шаг | PR | Голова PR | Дерево после шага |
|---|---|---|---|
| база | — | — | `787be6badcf990b166a6ea6fc06129d80b64737d` |
| 1 | [#37](https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/37) | `c0d907f29c128c8e22eab0729e74a3fb57e49e94` | `3641b36ad29e8e7038db5b12280812576ea184e6` |
| 2 | [#45](https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/45) | `80cf1ebb525ea53a80c2db84cac7d066f88502da` | `c97b6d86c73082ed920b6e1b855065ccfa5da030` |
| 3 | [#46](https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/46) | `139cdfbdaa0e5b3dcd41531fefc27c3375851e3f` | `e992fa2dab822bd9fc0169de619ed951ae6dad0f` |
| 4 | [#48](https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/48) | `056bbcf1279ed9c8eb442ef26d2e5ef723bdc464` | `d62a7a1a0d237a8f6ab60d25133f28df33a9271d` |
| 5 | [#49](https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/49) | `767ee18754b9979eddd390fa4ac10eb39799b3d3` | `676373e57d663302294d6308a97af3248c2632cb` |
| 6 | [#50](https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/50) | `7ce4b564ef25435abbc6db6fe37e3d634aad9e4b` | `30cb5d650f48d0a34771585cbf4ac0a8fe4288c4` |
| 7 | README форка | — | `2d2776434e88b19f30d49d028451e2649d880b73` |

Если голова PR на GitHub уже не равна хешу из таблицы, остановитесь: ветка `patched` собрана с этих коммитов.

### Подготовка

```bash
gh auth login
gh repo fork cloud-ru-tech/guardrails-llm-filter --clone
cd guardrails-llm-filter
git remote -v
git fetch upstream
git rev-parse upstream/main
git switch -c patched 15d75b4c803044b91edec6dc04e1a756d88e72da
git rev-parse 'HEAD^{tree}'
```

`upstream/main` должен быть `15d75b4c803044b91edec6dc04e1a756d88e72da`. Дерево базы — `787be6badcf990b166a6ea6fc06129d80b64737d`.

`gh repo fork --clone` сам добавляет remote `upstream`. Если форк уже есть, клонируйте его и выполните `git remote add upstream https://github.com/cloud-ru-tech/guardrails-llm-filter.git`.

Сверьте открытые PR:

```bash
gh pr list -R cloud-ru-tech/guardrails-llm-filter --state open --json number,createdAt,headRefOid,title
git fetch upstream pull/37/head:pr-37
git fetch upstream pull/45/head:pr-45
git fetch upstream pull/46/head:pr-46
git fetch upstream pull/48/head:pr-48
git fetch upstream pull/49/head:pr-49
git fetch upstream pull/50/head:pr-50
git rev-parse pr-37 pr-45 pr-46 pr-48 pr-49 pr-50
```

### PR #37

https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/37

Маскирование определений tools во всех трёх API-форматах. Squash проходит без конфликта.

```bash
git switch patched
git merge --squash pr-37
git commit -m "Apply upstream PR #37 (https://github.com/cloud-ru-tech/guardrails-llm-filter..."
git rev-parse 'HEAD^{tree}'
```

Ожидаемое дерево: `3641b36ad29e8e7038db5b12280812576ea184e6`.

### PR #45

https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/45

Лимит одного gRPC-сообщения management API: `GUARDRAILS_GRPC_MAX_MESSAGE_BYTES`.

```bash
git merge --squash pr-45
```

Конфликт только в `docs/configuration/README.md`. Это не `ours` и не `theirs`. Оставьте строку `GUARDRAILS_GRPC_MAX_MESSAGE_BYTES` из PR и строки `GUARDRAILS_UPSTREAM_REQUIRED` и `GUARDRAILS_UPSTREAM_BASE_URL` из уже собранного `patched`. Для `BASE_URL` берите формулировку `patched`: upstream обязателен, если `GUARDRAILS_UPSTREAM_REQUIRED=true`.

```bash
git add docs/configuration/README.md
git commit -m "Apply upstream PR #45 (https://github.com/cloud-ru-tech/guardrails-llm-filter..."
git rev-parse 'HEAD^{tree}'
```

Ожидаемое дерево: `c97b6d86c73082ed920b6e1b855065ccfa5da030`.

### PR #46

https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/46

Счётчики маскирования через общее хранилище: `GUARDRAILS_METRICS_SUMMARY_SOURCE`.

```bash
git merge --squash pr-46
```

Конфликты: `CHANGELOG.md`, `internal/config/config.go`, `internal/config/config_test.go`, `internal/metrics/metrics.go`. Это не `ours` и не `theirs`.

- В changelog сначала пункт про `GUARDRAILS_GRPC_MAX_MESSAGE_BYTES`, затем пункт про distributed masking counters.
- В `Load()` сначала проверка `GRPCMaxMessageBytes`, затем `switch` по `Metrics.SummarySource`.
- В тестах сначала `TestLoadGrpcMaxMessageBytes*`, затем `TestLoadMetricsSummarySource` и `TestBadSummarySrc`.
- В `metrics.go` сначала функции `mirrorIncr`, `TakePendingCounters`, `RestorePendingCounters` из PR, затем комментарий и `ObservePipelineDuration` уже собранной ветки.

```bash
git add CHANGELOG.md internal/config/config.go internal/config/config_test.go internal/metrics/metrics.go
git commit -m "Apply upstream PR #46 (https://github.com/cloud-ru-tech/guardrails-llm-filter..."
git rev-parse 'HEAD^{tree}'
```

Ожидаемое дерево: `e992fa2dab822bd9fc0169de619ed951ae6dad0f`.

### PR #48

https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/48

Тот же сюжет, что у #37, плюс маскирование `server_description` у Responses MCP tool.

```bash
git merge --squash pr-48
```

Конфликты: `CHANGELOG.md`, `pkg/llmutils/responses/extract.go`, `pkg/llmutils/responses/extract_test.go`, `pkg/llmutils/tools.go`, `pkg/llmutils/tools_test.go`. Squash не коммитьте: #48 почти целиком повторяет уже влитый #37. Ни `ours`, ни `theirs` здесь не выбирались.

```bash
git reset --hard HEAD
git cherry-pick 056bbcf1279ed9c8eb442ef26d2e5ef723bdc464
git commit --amend -m "Apply upstream PR #48 (https://github.com/cloud-ru-tech/guardrails-llm-filter..."
git rev-parse 'HEAD^{tree}'
```

Cherry-pick проходит без конфликта. В нём только дельта `server_description`. Ожидаемое дерево: `d62a7a1a0d237a8f6ab60d25133f28df33a9271d`.

### PR #49

https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/49

Engine-only API: `/v1/mask`, `/v1/unmask`, `GUARDRAILS_ENGINE_API_ADDR`, `GUARDRAILS_DATA_PLANE_ENABLED`.

```bash
git merge --squash pr-49
```

Конфликты: `README.md`, `docs/configuration/README.md`, `internal/app/app.go`, `internal/config/config.go`, `internal/config/config_test.go`. Это не `ours` и не `theirs`.

- В таблицах переменных сначала `GUARDRAILS_GRPC_MAX_MESSAGE_BYTES`, затем `GUARDRAILS_ENGINE_API_ADDR`, `GUARDRAILS_ENGINE_API_TOKEN`, `GUARDRAILS_DATA_PLANE_ENABLED`, `GUARDRAILS_API_IGNORE_UNKNOWN_FIELDS`. В `docs/configuration/README.md` после них остаётся `GUARDRAILS_UPSTREAM_REQUIRED` и формулировка `BASE_URL` из уже собранной ветки.
- В `Config` остаются и поле `Metrics`, и поля `Engine` / `DataPlaneEnabled`.
- В `Load()` остаются проверки gRPC, `SummarySource` и требование `ENGINE_API_TOKEN`.
- В тестах сначала тесты gRPC и summary, затем тесты engine API.
- В `app.go` оставьте условие `gatewaySrv != nil` из PR и лог scan-only из уже собранной ветки. Если gateway не поднят, пишите лог `GUARDRAILS_DATA_PLANE_ENABLED=false`.

```bash
git add README.md docs/configuration/README.md internal/app/app.go internal/config/config.go internal/config/config_test.go
git commit -m "Apply upstream PR #49 (https://github.com/cloud-ru-tech/guardrails-llm-filter..."
git rev-parse 'HEAD^{tree}'
```

Ожидаемое дерево: `676373e57d663302294d6308a97af3248c2632cb`.

### PR #50

https://github.com/cloud-ru-tech/guardrails-llm-filter/pull/50

Формат `decisions` и необязательный пробел после `event:` в SSE.

```bash
git merge --squash pr-50
```

Конфликты: `CHANGELOG.md`, `internal/sseproc/common/eventframe.go`, `internal/sseproc/common/eventframe_test.go`. Это не `ours` и не `theirs`.

- В changelog сначала пункт scan-only, затем пункт `decisions`.
- В парсере оставьте имя `fieldSpace`, не `dataLineSpace`. В комментарии упомяните Qwen MaaS и Kimi.
- В тесте оставьте оба случая без пробела из уже собранной ветки и добавьте кейс Kimi с именем `event and data lines without space (content_block_delta)`.

```bash
git add CHANGELOG.md internal/sseproc/common/eventframe.go internal/sseproc/common/eventframe_test.go
git commit -m "Apply upstream PR #50 (https://github.com/cloud-ru-tech/guardrails-llm-filter..."
git rev-parse 'HEAD^{tree}'
```

Ожидаемое дерево: `30cb5d650f48d0a34771585cbf4ac0a8fe4288c4`.

### README форка

```bash
git switch -c patched-docs
```

Замените `README.md` этим текстом. Конфликта нет.

```markdown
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
```

```bash
git add README.md
git commit -m "docs: describe patched fork, image, and benchmark table"
git switch patched
git merge --ff-only patched-docs
git rev-parse 'HEAD^{tree}'
git push -u origin patched patched-docs
```

Ожидаемое дерево: `2d2776434e88b19f30d49d028451e2649d880b73`.
