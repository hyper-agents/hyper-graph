# Каталог ассетов methodology layer

> Status: Draft
> Scope: карта concrete assets каталога `docs/methodology-layer/assets/`
> Role: hub навигации по каталогу ассетов; семантику каждого ассета владеет его собственная папка

Каталог содержит описания конкретных reusable assets. Как ассет подключается к проекту — [`../asset-connection.md`](../asset-connection.md); типы ассетов и композиции — [`../asset-taxonomy-and-composition-model.md`](../asset-taxonomy-and-composition-model.md).

| Каталог | Entry point | Что это |
|---|---|---|
| `batched-artifact-generation/` | [`index.md`](batched-artifact-generation/index.md) | Skill-asset пакетной генерации артефактов |
| `component-documentation-facade/` | [`index.md`](component-documentation-facade/index.md) | Фасад-component-документации |
| `knowledge-lifecycle/` | [`documentation-lifecycle-layers.md`](knowledge-lifecycle/documentation-lifecycle-layers.md) | Concrete `knowledge-lifecycle asset` `document-driven-development` |
| `project-context-entry-system/` | [`index.md`](project-context-entry-system/index.md) | Concrete `project-context-entry-system asset`: `AGENTS.md`, `project/` и шаблоны входа |
| `research-management/` | [`research-tree.md`](research-management/research-tree.md) | Concrete `research-management-system asset` `research-tree` (+ branches, knowledge, traceability) |
| `source-to-plan-processing/` | [`index.md`](source-to-plan-processing/index.md) | Обработка источников в план |
| `task-management/` | [`task-map.md`](task-management/task-map.md) | Concrete `task-management-system asset` `task-map` |
| `terms-management/` | [`terms-map.md`](terms-management/terms-map.md) | Concrete `terms-management-system asset` `terms-map` |
| `testing-system/` | [`test-map.md`](testing-system/test-map.md) | Concrete `testing-system asset` `test-map` (+ suites, traceability) |
| `traceability/` | [`index.md`](traceability/index.md) | Concrete `traceability-system asset`: Entity/Relationship registries и derived graph projection |

Этот файл владеет только картой каталога. Определения, инварианты и шаблоны каждого ассета живут в его папке и здесь не дублируются.
