## Название проекта: **Bank Recommendation Service**
### Стек технологий:
*   **Backend:** Java 17, Spring Boot 3.x (Web, Data JPA, Data JDBC).
*   **Databases:** PostgreSQL (основная для правил и статистики), H2 (внешняя база транзакций).
*   **Migration:** Liquibase.
*   **Cache:** Caffeine Cache.
*   **Documentation:** SpringDoc OpenAPI (Swagger).
*   **Integrations:** Telegram Bots SDK.
*   **Build Tool:** Maven.

### Краткое описание:
Сервис предназначен для персонализированного подбора банковских продуктов пользователям на основе их транзакционной активности. Система поддерживает как «жестко заданные» бизнес-логикой правила (статические), так и гибко настраиваемые через API правила (динамические). 

**Основные возможности:**
1. Получение рекомендаций через REST API и Telegram-бота.
2. Динамическое управление правилами фильтрации (CRUD).
3. Сбор статистики по срабатыванию правил.
4. Очистка кэша и получение мета-информации о приложении.

## REST API Documentation

Документация доступна по адресу: `http://localhost:8080/swagger-ui.html`

**Ключевые эндпоинты:**
*   `GET /recommendation/{user_id}` — Получение списка офферов.
*   `POST /rule` — Создание динамического правила.
*   `GET /rule/stats` — Просмотр статистики срабатываний.
*   `POST /management/clear-caches` — Очистка Caffeine кэша.
*   `GET /management/info` — Информация о версии приложения.

## Архитектура приложения
### Компонентная диаграмма:
Приложение построено по классической многослойной архитектуре.

```mermaid
graph TD
    subgraph Client_Layer
        TG[Telegram Bot]
        Mobile[Mobile/Web Client]
        Monitoring[External System]
    end

    subgraph App_Service
        RC[Recommendations Controller]
        RMC[Rule Management Controller]
        CMC[Cache Controller]
        RS[Recommendations Service]
        DRE[Dynamic Rule Evaluator]
    end

    subgraph Storage
        Postgres[(PostgreSQL: Rules & Stats)]
        H2[(H2: Transactional Data)]
    end

    Mobile --> RC
    TG --> RS
    RC --> RS
    RMC --> Postgres
    RS --> DRE
    DRE --> H2
    RS --> Postgres
    CMC --> RS
    Monitoring --> CMC
```

### Алгоритм выдачи рекомендаций (Activity Diagram):
Показывает логику объединения статических и динамических правил.

```mermaid
flowchart TD
    Start([Начало: Запрос UserID]) --> StaticRules{Проверка статических правил}
    
    subgraph "Статические правила (ТЗ-1)"
        StaticRules --> Rule1[Invest 500]
        StaticRules --> Rule2[Top Saving]
        StaticRules --> Rule3[Simple Loan]
    end
    
    Rule1 & Rule2 & Rule3 --> FetchDynamic[Загрузка динамических правил из БД]
    
    subgraph "Динамические правила"
        FetchDynamic --> LoopStart{Цикл по правилам}
        LoopStart -- Есть правило --> Eval[Выполнение SQL запросов правила]
        Eval --> Condition{Все условия совпали?}
        Condition -- Да --> AddList[Добавить в список и инкрементировать стат.]
        Condition -- Нет --> LoopStart
        AddList --> LoopStart
    end
    
    LoopStart -- Правил больше нет --> Result[Сборка финального списка DTO]
    Result --> End([Конец: Отправка ответа])
```

## Инструкция по развертыванию
### Требуемые сервисы:
1.  **JRE 17** или выше.
2.  **PostgreSQL** (база `bank`).
3.  **H2 Database** (файл транзакций `transaction.mv.db` должен быть в корне или доступен по пути).

### Сборка:
Выполните команду в корне проекта:
```bash
./mvnw clean package
```
Файл будет создан в `target/bank-service-0.0.1-SNAPSHOT.jar`.

### Запуск:
```bash
java -jar target/bank-service-0.0.1-SNAPSHOT.jar
```

### Переменные окружения (Environment Variables):
Для связывания с БД и настройки бота используйте следующие переменные:

| Свойство | Переменная окружения | Описание |
|:---|:---|:---|
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` | URL к PostgreSQL (jdbc:postgresql://...) |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` | Пользователь Postgres |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` | Пароль Postgres |
| `application.recommendations-db.url` | `APPLICATION_RECOMMENDATIONS_DB_URL` | URL к H2 (jdbc:h2:file:...) |
| `telegram.bot.token` | `TELEGRAM_BOT_TOKEN` | Токен вашего бота |

## Описание требований
### Акторы:
1.  **Пользователь:** Хочет получать актуальные банковские предложения.
2.  **Менеджер:** Управляет правилами и анализирует их эффективность.
3.  **Внешняя система:** Робот или мониторинг, обслуживающий кэш и проверяющий статус.

### User Stories:
| ID | Роль | Требование |
|:---|:---|:---|
| US-01 | Пользователь | Как пользователь, я хочу получить список рекомендаций через API по моему UUID, чтобы знать, какие продукты мне доступны. |
| US-02 | Пользователь | Как пользователь, я хочу запросить рекомендации через Telegram-бота по моему username, чтобы получить информацию в удобном мессенджере. |
| US-03 | Менеджер | Как менеджер, я хочу создавать, просматривать и удалять динамические правила, чтобы быстро реагировать на изменения рынка. |
| US-04 | Менеджер | Как менеджер, я хочу видеть статистику по количеству выдач для каждого правила, чтобы оценивать их популярность. |
| US-05 | Внешняя система | Как система мониторинга, я хочу сбрасывать кэш приложения через API, чтобы данные всегда были актуальными после обновлений во внешней БД. |
| US-06 | Внешняя система | Как система мониторинга, я хочу получать версию и название приложения, чтобы убедиться в корректности развернутого артефакта. |

### Нефункциональные требования (NFR):
*   **NFR-01 (Производительность):** Ответ по рекомендациям должен занимать не более 500мс (использование кэширования Caffeine).
*   **NFR-02 (Надежность):** Данные о правилах и статистике должны сохраняться в транзакционной БД PostgreSQL.
*   **NFR-03 (Масштабируемость):** Добавление новых статических правил не должно ломать логику обработки динамических.

### Use Case Diagram:
```mermaid
flowchart LR
    %% Определение акторов (используем иконки или текст)
    U((Пользователь))
    M((Менеджер))
    E((Внешняя система))

    %% Определение вариантов использования (овалы)
    subgraph Use_Cases [Варианты использования]
        UC1([Получение рекомендаций через API])
        UC2([Получение рекомендаций через Telegram])
        UC3([Управление динамическими правилами])
        UC4([Просмотр статистики правил])
        UC5([Очистка кэша])
        UC6([Получение инфо о сервисе])
    end

    %% Связи
    U --- UC1
    U --- UC2
    M --- UC3
    M --- UC4
    E --- UC5
    E --- UC6

    %% Стилизация
    style U fill:#f9f,stroke:#333,stroke-width:2px
    style M fill:#bbf,stroke:#333,stroke-width:2px
    style E fill:#dfd,stroke:#333,stroke-width:2px
```

## Таблица отслеживания
| Requirement ID | Название | Merge Request / Branch | Status |
|:---:|:---:|:---:|:---:|
| US-01 | Задача№1 | https://github.com/Eremeev-O/BankService/tree/EOA1 | Done |
| US-05 | Сброс кеша рекомендаций | https://github.com/Eremeev-O/BankService/tree/Astro_4_clearCache | Done |
| US-02 | Подключение телеграмм бота | https://github.com/Eremeev-O/BankService/tree/EOA_Telegram | Done |
| US-03 | Необходимо создать API в системе для динамического добавления правил рекомендаций и рекомендуемых продуктов | https://github.com/Eremeev-O/BankService/tree/EOA5FINAL | Done |
| US-04 | Статистика срабатывания правил рекомендаций | https://github.com/Eremeev-O/BankService/tree/EOA5FINAL | Done |
| US-06 | Подготовка к продакшену | https://github.com/Eremeev-O/BankService/tree/Astro_5_Production | Done |

