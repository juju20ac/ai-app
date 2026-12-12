# DQ Notification System – Snowflake SQL

## 1. Prerequisites

Select the target database and schema before executing the DDL. Replace example source names and email addresses with approved values. Execute the configuration table DDL before the history table DDL.

## 2. Notification configuration table

```sql
CREATE TABLE IF NOT EXISTS DQ_NOTIFICATION_CONFIG (
    ID VARCHAR(36) DEFAULT UUID_STRING() NOT NULL,
    TABLE_NAME VARCHAR(500) NOT NULL,
    FREQUENCY VARCHAR(20) NOT NULL,
    SCHEDULE_START TIMESTAMP_LTZ NOT NULL,
    SCHEDULE_END TIMESTAMP_LTZ,
    TIME_ZONE VARCHAR(100) DEFAULT 'UTC',
    RECIPIENT_EMAIL VARCHAR(5000) NOT NULL,
    IS_ACTIVE BOOLEAN DEFAULT TRUE,
    NEXT_RUN_AT TIMESTAMP_LTZ NOT NULL,
    CREATED_BY VARCHAR(255) DEFAULT CURRENT_USER(),
    CREATED_AT TIMESTAMP_LTZ DEFAULT CURRENT_TIMESTAMP(),
    UPDATED_BY VARCHAR(255),
    UPDATED_AT TIMESTAMP_LTZ,
    CONSTRAINT PK_DQ_NOTIFICATION_CONFIG PRIMARY KEY (ID)
);
```

Stores Streamlit notification subscriptions. TABLE_NAME is the fully qualified source object name; FREQUENCY is DAILY, WEEKLY or MONTHLY. A NULL SCHEDULE_END means no expiration. TIME_ZONE defines the local scheduling calendar; NEXT_RUN_AT stores the next due instant. RECIPIENT_EMAIL contains one or more comma-separated approved recipients.

## 3. Notification run history table

```sql
CREATE TABLE IF NOT EXISTS DQ_NOTIFICATION_RUN_HISTORY (
    NOTIFICATION_ID VARCHAR(36) DEFAULT UUID_STRING() NOT NULL,
    CONFIG_ID VARCHAR(36) NOT NULL,
    TABLE_NAME VARCHAR(500) NOT NULL,
    FREQUENCY VARCHAR(20) NOT NULL,
    RECIPIENT_EMAIL VARCHAR(5000) NOT NULL,
    SCHEDULED_AT TIMESTAMP_LTZ NOT NULL,
    RAN_AT TIMESTAMP_LTZ DEFAULT CURRENT_TIMESTAMP(),
    COMPLETED_AT TIMESTAMP_LTZ,
    WINDOW_START TIMESTAMP_LTZ,
    WINDOW_END TIMESTAMP_LTZ,
    STATUS VARCHAR(30) DEFAULT 'IN_PROGRESS',
    FAILED_RULE_COUNT NUMBER(38,0),
    FAILED_RECORD_COUNT NUMBER(38,0),
    EMAIL_SUBJECT VARCHAR(1000),
    EMAIL_BODY VARCHAR,
    NOTIFICATION_PAYLOAD VARIANT,
    EMAIL_SUBMITTED_AT TIMESTAMP_LTZ,
    RETRY_COUNT NUMBER(10,0) DEFAULT 0,
    ERROR_MESSAGE VARCHAR,
    CREATED_AT TIMESTAMP_LTZ DEFAULT CURRENT_TIMESTAMP(),
    UPDATED_AT TIMESTAMP_LTZ,
    CONSTRAINT PK_DQ_NOTIFICATION_RUN_HISTORY PRIMARY KEY (NOTIFICATION_ID),
    CONSTRAINT FK_DQ_NOTIFICATION_CONFIG FOREIGN KEY (CONFIG_ID)
        REFERENCES DQ_NOTIFICATION_CONFIG(ID),
    CONSTRAINT UQ_DQ_NOTIFICATION_RUN UNIQUE (CONFIG_ID, SCHEDULED_AT)
);
```

One configuration can have many scheduled executions. History captures the configuration snapshot, processing window, failure summary, email submission and retry details. Reuse the notification ID for retries of the same scheduled execution.

| Status | Meaning |
|---|---|
| IN_PROGRESS | Processing started |
| SUBMITTED | Email submitted to Snowflake, not necessarily delivered |
| NO_FAILURES | Processing completed without new failures |
| FAILED | Processing failed |
| RETRY_PENDING | Awaiting retry |
| SUBMISSION_UNKNOWN | Email submission outcome uncertain |

## 4. Sample configuration insert

```sql
INSERT INTO DQ_NOTIFICATION_CONFIG (
    TABLE_NAME, FREQUENCY, SCHEDULE_START, SCHEDULE_END,
    TIME_ZONE, RECIPIENT_EMAIL, NEXT_RUN_AT
)
VALUES (
    'DQ_DB.DQ_SCHEMA.VW_COMPLETENESS_VIOLATIONS',
    'DAILY',
    '2026-12-15 08:00:00 -05:00'::TIMESTAMP_LTZ,
    NULL,
    'America/New_York',
    'user@example.com',
    '2026-12-15 08:00:00 -05:00'::TIMESTAMP_LTZ
);
```

## 5. Identify due notifications

```sql
SELECT *
FROM DQ_NOTIFICATION_CONFIG
WHERE IS_ACTIVE = TRUE
    AND SCHEDULE_START <= CURRENT_TIMESTAMP()
    AND NEXT_RUN_AT <= CURRENT_TIMESTAMP()
    AND (SCHEDULE_END IS NULL OR SCHEDULE_END >= CURRENT_TIMESTAMP())
ORDER BY NEXT_RUN_AT;
```

## 6. Capture notification execution

Execute from Snowpark Python using bind parameters: notification ID and configuration ID, in that order. Generate the notification ID using `SELECT UUID_STRING()` before inserting. This insert is for a new run only, not a retry.

```sql
INSERT INTO DQ_NOTIFICATION_RUN_HISTORY (
    NOTIFICATION_ID, CONFIG_ID, TABLE_NAME, FREQUENCY,
    RECIPIENT_EMAIL, SCHEDULED_AT, RAN_AT, STATUS
)
SELECT
    ?, ID, TABLE_NAME, FREQUENCY,
    RECIPIENT_EMAIL, NEXT_RUN_AT, CURRENT_TIMESTAMP(), 'IN_PROGRESS'
FROM DQ_NOTIFICATION_CONFIG
WHERE ID = ?;
```

## 7. Retrieve notification history

```sql
SELECT
    NOTIFICATION_ID, CONFIG_ID, TABLE_NAME, FREQUENCY,
    RECIPIENT_EMAIL, SCHEDULED_AT, RAN_AT, COMPLETED_AT,
    STATUS, FAILED_RULE_COUNT, FAILED_RECORD_COUNT,
    RETRY_COUNT, ERROR_MESSAGE
FROM DQ_NOTIFICATION_RUN_HISTORY
ORDER BY RAN_AT DESC;
```

## 8. Implementation considerations

- Standard Snowflake tables do not enforce primary key, foreign key or unique constraints. Use controlled execution and explicit duplicate prevention in the processing logic.
- Validate frequency, schedule dates, time zone, recipient eligibility and approved source names in Streamlit and the processing job.
- Populate UPDATED_BY and UPDATED_AT explicitly when updating configurations; capture the actual application user.
- Calculate recurring schedules in the configured time zone, including daylight saving and month-end handling.
- Advance the processing window only after successful processing or a confirmed no-failure result. Validate source refresh readiness first.
- Email submission and history updates are not atomic. Reconcile uncertain submissions before retrying.
- Store only summarized failure data, not raw failed records. Do not sum overlapping failed-record counts without validated semantics.
- Restrict history and configuration access to authorized users.
- CREATE TABLE IF NOT EXISTS does not migrate existing tables.

## 9. Assumptions and pending decisions

The two-table design supports a Snowflake Task with a Snowpark Python stored procedure or an externally scheduled Python script. The target database/schema, new-failure definition, polling interval, retry policy and monthly scheduling behavior remain to be finalized. The SQL has not been executed against the target Snowflake environment. The sample email and source object are placeholders. The due query is for normal scheduled runs; retry and recovery logic must be implemented separately.
