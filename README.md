# Функциональность обращений в личном кабинете лизингополучателя

Публичный аналитический кейс по подаче и сопровождению обращений: реструктуризация, справка о задолженности, страховые случаи и изменение НДС.

> **NDA:** материалы обезличены. Реальное название компании, URL, API-endpoints, идентификаторы, клиентские и договорные данные, коммерческие условия и закрытые регламенты не публикуются.

## Структура

Документация организована по четырём разделам:

1. [Требования](docs/04-analysis-template.md#1-требования)
2. [Архитектура](docs/04-analysis-template.md#2-архитектура)
3. [База данных](docs/04-analysis-template.md#3-база-данных)
4. [Интеграции](docs/04-analysis-template.md#4-интеграции)

## Диаграммы и исходные коды

Отдельные исходники диаграмм для самостоятельного рендеринга:

- [C1 — System Context (PlantUML)](docs/diagrams/c4-c1-context.puml)
- [C2 — Container (PlantUML)](docs/diagrams/c4-c2-container.puml)
- [C3 — Component (PlantUML)](docs/diagrams/c4-c3-component.puml)
- [Sequence — создание обращения (PlantUML)](docs/diagrams/sequence-create-appeal.puml)
- [Sequence — восстановление передачи (PlantUML)](docs/diagrams/sequence-recovery.puml)
- [Sequence — маршрутизация (PlantUML)](docs/diagrams/sequence-routing.puml)
- [ER-модель (DBML)](docs/diagrams/er-appeals.dbml)

Для C1–C3 используется библиотека C4-PlantUML. Для ER-модели используется DBML, который можно вставить в [dbdiagram.io](https://dbdiagram.io/d).

## Дополнительные материалы

- [Обзор функциональности](docs/01-feature-overview.md)
- [Обращения по теме изменения НДС](docs/02-vat-requests.md)
- [Границы достоверности и открытые вопросы](docs/03-information-gaps.md)
- [C4-модель](docs/05-c4-architecture.md)

## Принцип достоверности

Подтверждённые бизнес-факты отделены от аналитических моделей и планируемых улучшений. Использование Apache Kafka подтверждено. Автоматическая проверка и повторная передача зависших обращений описана как планируемое TO-BE. Неизвестные технические детали не выдумываются.
