# DQ Notification System – Jira User Stories

**Epic:** DQ Notification Framework – Automated Email Notifications

## Implementation stories

### Story 1 – Enhance DQ Tables and Views with Required Notification Attributes

**Description:** As a DQ application user, I want existing DQ tables and views to provide the required notification attributes so that the framework can accurately identify and report new DQ failures.

**Scope:**
- Review all seven existing DQ tables and views.
- Add or expose missing columns identified in the gap analysis.
- Standardize rule identification and execution metadata.
- Validate failure counts and source refresh behavior.
- Ensure attributes support incremental failure identification.

### Story 2 – Design and Implement DQ Notification Configuration and Run History Tables

**Description:** As a DQ application user, I want notification configurations and execution history maintained in Snowflake so that schedules and executions can be managed and audited.

**Scope:**
- Create `DQ_NOTIFICATION_CONFIG` with daily, weekly and monthly frequencies, schedule start/end, recipients and audit attributes.
- Create `DQ_NOTIFICATION_RUN_HISTORY` with notification ID, configuration ID, table name, frequency, execution timestamp and status.
- Maintain failure counts, error details and retry information.

### Story 3 – Implement DQ Notification Configuration Management in Streamlit

**Description:** As a DQ application user, I want to configure and manage notification preferences through the existing Streamlit application so that I receive DQ failure notifications based on my preferred schedule.

**Scope:**
- Select a DQ source table or view.
- Support daily, weekly and monthly frequencies and schedule start/end dates.
- Capture email recipients.
- Create, update, enable and disable configurations.
- Display existing configurations.
- Validate configuration details before saving and maintain audit information.

### Story 4 – Develop Python-Based DQ Notification Processing Framework

**Description:** As a DQ application user, I want automated processing that identifies new DQ failures based on configured schedules so that I receive relevant and actionable failure summaries.

**Scope:**
- Read active and due configurations.
- Generate a unique notification ID before each scheduled execution and insert initial run history.
- Implement source-specific processing for all seven DQ tables and views.
- Identify new failures within the applicable processing window.
- Consolidate failed business rules, KPIs and failed-record counts.
- Prevent duplicate processing.
- Calculate and update the next scheduled execution.
- Implement exception handling and retry logic.

**Recommended implementation:** Snowpark Python Stored Procedure executed through a Snowflake Task.

### Story 5 – Implement Snowflake Task for Automated DQ Notification Scheduling

**Description:** As a DQ application user, I want notification jobs to execute automatically based on configured schedules without manual intervention or dependency on a Streamlit session.

**Scope:**
- Create a centralized Snowflake Task at a predefined interval.
- Invoke the Python notification processing stored procedure.
- Process due configurations supporting daily, weekly and monthly schedules.
- Respect activation and expiration dates.
- Prevent overlapping or duplicate executions.
- Enable task execution monitoring.

### Story 6 – Implement Consolidated DQ Failure Email Notifications

**Description:** As a DQ application user, I want consolidated email notifications containing DQ failure summaries so that I can identify and address data quality issues.

**Scope:**
- Integrate Snowflake Email Integration and validate recipient eligibility.
- Design a standardized email template with source-specific content.
- Include notification ID, source table/view, reporting period, failed business rules or KPIs and failed-record counts where available.
- Exclude raw failed records and sensitive data.
- Send emails when applicable failures are identified.
- Capture email submission status and errors in run history.

### Story 7 – Implement DQ Notification History and Execution Monitoring in Streamlit

**Description:** As a DQ application user, I want to view historical notification executions in Streamlit so that I can track previously processed notifications and their status.

**Scope:**
- Display execution history and filters by table/view, frequency, execution date and status.
- Display notification ID, execution timestamp and failure counts.
- Display submitted, failed, in-progress and no-failure statuses.
- Display historical notification summaries.
- Display error details to authorized users.

### Story 8 – Perform End-to-End Testing and Deployment of DQ Notification Framework

**Description:** As a DQ application user, I want the framework thoroughly tested and deployed so that automated notifications are reliable and accurate.

**Scope:**
- Validate configuration management and all seven source objects.
- Test daily, weekly and monthly scheduling and schedule start/end dates.
- Validate incremental failure identification.
- Test email notifications and recipient validation.
- Validate duplicate prevention, failure handling and retries.
- Validate execution history.
- Deploy the solution and enable the Snowflake Task.

## Documentation stories

### Story 9 – Prepare DQ Notification System Requirements and Source Data Gap Analysis

**Description:** As a solution designer, I want to analyze and document functional requirements and existing DQ source objects so that the development team understands notification requirements and data dependencies.

**Scope:**
- Document functional requirements.
- Analyze all seven existing DQ tables and views.
- Identify required and missing columns for each source object.
- Document required versus recommended attributes.
- Identify data dependencies and refresh requirements.
- Document incremental failure identification requirements.
- Identify assumptions, limitations and open questions.
- Review requirements with stakeholders.

### Story 10 – Prepare DQ Notification System Solution Design and Architecture Document

**Description:** As a solution designer, I want a detailed solution design document so that the development team can implement a scalable, configurable and maintainable DQ Notification System.

**Scope:**
- Document end-to-end architecture.
- Evaluate Snowflake Task with Python Stored Procedure versus external Cron Task with Python Script.
- Document the recommended approach and rationale.
- Prepare architecture and workflow diagrams.
- Document Streamlit configuration functionality.
- Define configuration and run history data models.
- Document daily, weekly and monthly scheduling.
- Define notification processing and email generation workflows.
- Document error handling, retries and duplicate prevention.
- Document security and access requirements.
- Review and finalize the design with stakeholders.

### Story 11 – Prepare DQ Notification System Implementation Plan

**Description:** As a technical lead, I want a detailed implementation plan so that development activities can be executed in a structured manner with clearly defined dependencies and deliverables.

**Scope:**
- Identify implementation activities and technical components.
- Define development sequence and dependencies.
- Identify required Snowflake objects and Streamlit enhancements.
- Document development and deployment prerequisites.
- Identify technical risks and mitigation strategies.
- Define testing and validation requirements.
- Create implementation-related Jira user stories.
- Document milestones and estimated timelines.

### Story 12 – Prepare DQ Notification System Technical and Operational Documentation

**Description:** As a support and maintenance team member, I want comprehensive technical and operational documentation so that the system can be monitored, maintained and supported effectively.

**Scope:**
- Document implemented technical components and configuration management.
- Document Snowflake Task and Python Stored Procedure execution.
- Document notification history and execution statuses.
- Document email integration and recipient validation.
- Prepare troubleshooting and failure recovery guidelines.
- Document retry and reprocessing procedures.
- Document deployment and configuration instructions.
- Prepare operational monitoring and maintenance guidelines.

## Recommended implementation sequence

| Story | Component | Dependency | Priority |
|---|---|---|---|
| 9 | Requirements and gap analysis | None | High |
| 10 | Solution design | 9 | High |
| 11 | Implementation planning | 9, 10 | High |
| 1 | DQ source enhancements | Design review | High |
| 2 | Database tables | Design review | High |
| 3 | Streamlit configuration | 2 | High |
| 4 | Python processing framework | 1, 2 | High |
| 5 | Snowflake Task | 4 | High |
| 6 | Email notifications | 4 | High |
| 7 | Streamlit notification history | 2 | Medium |
| 8 | Testing and deployment | 1–7 | High |
| 12 | Technical and operational documentation | During implementation; finalize with deployment | High |

## Design assumptions and pending decisions

- Recommended architecture: Snowflake Task with Snowpark Python Stored Procedure; external cron with Python remains an alternative for design evaluation.
- Streamlit is used for configuration and history visualization; background processing is independent of user sessions.
- Email is the only notification channel.
- Finalize the definition of new failures, polling interval, scheduling time zone, monthly scheduling behavior and source refresh dependencies.
- Email submission success does not guarantee delivery.
- Priorities and dependencies are proposed for planning and subject to stakeholder review.

**Total: 1 Epic, 8 implementation stories and 4 documentation stories.**
