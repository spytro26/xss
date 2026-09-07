## Database Schema

```mermaid
erDiagram

    USERS {
        uuid id PK
        string name
        string email
        string phone
        string password
        string auth_method
        string status
        timestamp created_at
        timestamp updated_at
    }

    DOCUMENTS {
        uuid id PK
        uuid created_by_id FK
        string status
        boolean is_deleted
        timestamp created_at
        timestamp updated_at
        uuid current_version_id FK
        string title
        string email_subject
        string email_message
        int signing_order
        int current_sequence
        boolean is_template
        timestamp expires_at
        boolean sent
        timestamp completed_at
        timestamp cancelled_at
        string completed_file_key
        string certificate_file_key
        uuid source_template_id FK
        uuid bulk_send_id FK
    }

    DOCUMENT_VERSIONS {
        uuid id PK
        uuid document_id FK
        int version_number
        string storage_key
        timestamp created_at
        string original_filename
        string mime_type
        bigint file_size_bytes
        int page_count
        string sha256
        uuid created_by_id FK
    }

    ASSIGNMENTS {
        uuid id PK
        uuid document_id FK
        uuid assignee_id FK
        uuid assigned_by_id FK
        int sequence
        string status
        timestamp expires_at
        timestamp signed_at
        timestamp created_at
        timestamp updated_at
        string assignee_email
        string assignee_name
        string assignee_phone
        string role
        uuid role_id FK
        string access_token_hash
        timestamp token_expires_at
        string access_code_hash
        string otp_code_hash
        timestamp otp_expires_at
        int otp_attempts
        timestamp consent_accepted_at
        string signed_ip
        string signed_user_agent
        uuid signed_version_id FK
        timestamp sent_at
        timestamp notified_at
        timestamp viewed_at
        timestamp declined_at
        string decline_reason
        int reminder_count
        timestamp last_reminder_at
    }

    DOCUMENT_FIELDS {
        uuid id PK
        uuid document_version_id FK
        uuid assignment_id FK
        string type
        int page_number
        float x_ratio
        float y_ratio
        float width_ratio
        float height_ratio
        boolean required
        timestamp created_at
        timestamp updated_at
        uuid role_id FK
        boolean is_sender_field
        string label
        string placeholder
        string default_value
        int tab_order
    }

    FIELD_VALUES {
        uuid id PK
        uuid field_id FK
        uuid assignment_id FK
        uuid filled_by_user_id FK
        string value
        timestamp created_at
        timestamp updated_at
        string signature_type
        string storage_key
        string mime_type
        float width_px
        float height_px
        string font_key
        string vector_data
        string original_filename
        string filled_ip
        string filled_user_agent
    }

    SIGNATURE_FONTS {
        string key PK
        string display_name
        string font_family
        string storage_key
        boolean is_active
        int sort_order
        timestamp created_at
        timestamp updated_at
    }

    USER_SIGNATURES {
        uuid id PK
        uuid user_id FK
        string kind
        string signature_type
        string storage_key
        string value_text
        string font_key FK
        string vector_data
        float width_px
        float height_px
        boolean is_default
        timestamp created_at
        timestamp updated_at
    }

    SIGNER_ROLES {
        uuid id PK
        uuid document_id FK
        string role_key
        string name
        string role
        int sequence
        timestamp created_at
        timestamp updated_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid document_id FK
        uuid actor_user_id FK
        string action
        json metadata
        timestamp created_at
        string actor_type
        uuid actor_assignment_id FK
        string actor_email
        string actor_name
        string ip_address
        string user_agent
    }

    BULK_SENDS {
        uuid id PK
        uuid template_document_id FK
        uuid created_by_id FK
        string name
        string csv_storage_key
        string status
        int total_rows
        int processed_rows
        int succeeded_rows
        int failed_rows
        timestamp started_at
        timestamp completed_at
        timestamp created_at
        timestamp updated_at
    }

    BULK_SEND_RECIPIENTS {
        uuid id PK
        uuid bulk_send_id FK
        int row_number
        json recipients
        json field_values
        uuid document_id FK
        string status
        string error_message
        timestamp created_at
        timestamp updated_at
    }

    USERS ||--o{ DOCUMENTS : "creates"
    USERS ||--o{ DOCUMENT_VERSIONS : "creates"
    USERS ||--o{ ASSIGNMENTS : "assigned_by"
    USERS ||--o{ ASSIGNMENTS : "assignee"
    USERS ||--o{ FIELD_VALUES : "fills"
    USERS ||--o{ USER_SIGNATURES : "owns"
    USERS ||--o{ AUDIT_LOGS : "actor"
    USERS ||--o{ BULK_SENDS : "creates"

    DOCUMENTS ||--o{ DOCUMENT_VERSIONS : "has"
    DOCUMENTS ||--o{ ASSIGNMENTS : "has"
    DOCUMENTS ||--o{ SIGNER_ROLES : "has"
    DOCUMENTS ||--o{ AUDIT_LOGS : "has"
    DOCUMENTS ||--o{ BULK_SEND_RECIPIENTS : "generates"
    DOCUMENTS ||--o| DOCUMENT_VERSIONS : "current_version"
    DOCUMENTS ||--o| DOCUMENTS : "source_template"

    DOCUMENT_VERSIONS ||--o{ DOCUMENT_FIELDS : "contains"

    ASSIGNMENTS ||--o{ DOCUMENT_FIELDS : "has"
    ASSIGNMENTS ||--o{ FIELD_VALUES : "has"
    ASSIGNMENTS ||--o{ AUDIT_LOGS : "actor"

    DOCUMENT_FIELDS ||--o{ FIELD_VALUES : "has"

    SIGNER_ROLES ||--o{ ASSIGNMENTS : "role"
    SIGNER_ROLES ||--o{ DOCUMENT_FIELDS : "field_role"

    SIGNATURE_FONTS ||--o{ USER_SIGNATURES : "font"

    BULK_SENDS ||--o{ BULK_SEND_RECIPIENTS : "has"
    BULK_SEND_RECIPIENTS ||--o| DOCUMENTS : "creates"
```
