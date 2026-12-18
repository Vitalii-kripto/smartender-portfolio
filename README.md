# Smartender | AI-assisted tender management
**Виталий Иванов · AI application development & business automation**

[English](#english) · [Общее портфолио](https://github.com/Vitalii-kripto/ai-developer-portfolio)

## О проекте
Веб-платформа автоматизации тендерных продаж: от поиска закупок и CRM до извлечения требований, юридического анализа и коммерческих расчётов. Проект развивается и проходит тестирование; это демонстрация реализованных функций, а не заявление о завершённой промышленной приёмке.

## Возможности
- Поиск закупок, фильтры и интеграция с ЕИС; управление стадиями сделки и сроками.
- Извлечение товарных позиций и требований из PDF, DOCX, XLS/XLSX с указанием источников.
- Подбор технических аналогов и работа с товарными каталогами и прайс-листами.
- ИИ-юрист: анализ закупочной документации, выявление рисков, подготовка рекомендаций.
- Расчёт стоимости, логистики, коммерческих условий и рентабельности.
- Сохранение результатов обработки, автоматизированные проверки и регрессионное тестирование.

## Архитектура (обзор)
```mermaid
flowchart TD
  A[React / TypeScript UI] --> B[FastAPI backend]
  B --> C[Document parsing and extraction]
  B --> D[Catalog and price matching]
  B --> E[Legal and commercial analysis]
  C --> F[LLM APIs]
  E --> F
  B --> G[SQLite / SQLAlchemy]
  B --> H[Search and procurement sources]
```
**Стек:** Python, FastAPI, React, TypeScript, Vite, Tailwind CSS, SQLite, SQLAlchemy, Gemini / DeepSeek, Docker.

## Демонстрация
- [Юридический анализ](legal-analysis.jpg) — реальный отчёт с рекомендациями и выявленными рисками.
- [Извлечение ТЗ](requirements-extraction.jpg) — извлечённые позиции, количества, цены и контроль полноты. На примере видны предупреждения о неполных характеристиках.

![Юридический анализ](legal-analysis.jpg)

![Извлечение требований](requirements-extraction.jpg)

## Мой вклад
Постановка требований, проектирование прикладных решений, разработка с использованием ИИ, интеграция, тестирование и аудит. Публичный репозиторий содержит только демонстрационные материалы, не исходный код, внутреннюю документацию или базы данных.

## English
Smartender is an AI-assisted tender-management application covering procurement search, CRM, document extraction, technical product matching, legal review and commercial calculations. Its high-level architecture combines a React/TypeScript interface, FastAPI, SQLAlchemy/SQLite and LLM APIs. The screenshots illustrate actual workflows, including uncertainty indicators; the project remains under active development. My contribution includes requirements, AI-assisted implementation, integration, testing and review. This repository is a documentation-only showcase.

## Дополнительные экраны / More screenshots
Рабочие финансовые сведения и данные сделок скрыты в публичной версии.

![Dashboard](dashboard.jpg)

![CRM](crm.jpg)

[Workflow and validation example / Сценарий и проверки](WORKFLOW.md)
