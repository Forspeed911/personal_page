# Governance Setup

## 1. Workstream Owners (RACI — Solo Delivery)

| Workstream | Description                 | Responsible (R) | Accountable (A) | Consulted (C) | Informed (I) |
| ---------- | --------------------------- | --------------- | --------------- | ------------- | ------------ |
| A          | Knowledge Catalog & Sources | Andrey          | Andrey          | Andrey        | Andrey       |
| B          | Capability Architecture     | Andrey          | Andrey          | Andrey        | Andrey       |
| C          | Data Model & Platform       | Andrey          | Andrey          | Andrey        | Andrey       |
| D          | Mapping & Statuses          | Andrey          | Andrey          | Andrey        | Andrey       |
| E          | Quizzes & Assessments       | Andrey          | Andrey          | Andrey        | Andrey       |
| F          | Layers & Insights           | Andrey          | Andrey          | Andrey        | Andrey       |
| G          | Frontend & UX               | Andrey          | Andrey          | Andrey        | Andrey       |

> При появлении дополнительных участников таблица может быть расширена.

## 2. Tooling Decision Log


| Capability            | Candidate Tool                      | Decision | Owner  | Notes                                                     |
| --------------------- | ----------------------------------- | -------- | ------ | --------------------------------------------------------- |
| Knowledge catalog     | Obsidian                            | Approved | Andrey | Хранение md-файлов из `knowledge_base/` + ссылки          |
| Data model storage    | Google Sheets → PostgreSQL          | Approved | Andrey | Промежуточно Sheets, затем БД                             |
| UX prototyping        | Figma (free)                        | Approved | Andrey | Используется только для макетов и UX-исследований         |
| Visualization runtime | Custom frontend (Next.js stack)     | Approved | Andrey | Полностью собственная реализация, без платных лицензий    |
| Frontend stack        | Next.js + Tailwind/Chakra + Zustand | Approved | Andrey | Адаптация AICreatorPack + визуализация capability         |
| Issue tracking        | Jira                                | Approved | Andrey | Персональный Kanban, Weekly review                        |

## 3. Workshop Schedule


| Workshop            | Objective                                                    | Participants | Date  | Prep                             |
| ------------------- | ------------------------------------------------------------ | ------------ | ----- | -------------------------------- |
| Capability Criteria | Согласовать определение и критерии capability                | Andrey       | _TBD_ | Прочитать capability_framework   |
| Data Model Kickoff  | Утвердить сущности и интеграции                              | Andrey       | _TBD_ | Черновик ER-диаграммы            |
| UX Discovery        | Описать пользовательские сценарии и адаптацию AICreatorPack  | Andrey       | _TBD_ | Список сценариев                 |

## 4. Action Items

1. Подтвердить, что Andrey ведёт все workstream'ы и обновить статус в таск-трекере.
2. Зафиксировать решения по инструментам (см. таблицу) и подготовить ссылки/шаблоны.
3. Назначить даты личных воркшоп-сессий (не позже конца 2 недели) и забронировать время.
