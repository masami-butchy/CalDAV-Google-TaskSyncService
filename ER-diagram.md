## ER図
```mermaid
erDiagram
    USERS ||--o{ ACCOUNTS : has         %% 例: 自社ID/SSO
    USERS ||--o{ DEVICES : uses
    USERS ||--o{ AUDIT_LOGS : generates

    ACCOUNTS ||--o{ SYNC_CONNECTIONS : owns
    SYNC_CONNECTIONS {
      uuid id PK
      uuid account_id FK
      string provider                    %% google|icloud|caldav 等
      string endpoint_url                %% CalDAVサーバ等
      string auth_type                   %% oauth2|basic|appPassword
      text   access_token
      text   refresh_token
      timestamptz token_expires_at
      jsonb  scopes
      timestamptz created_at
      timestamptz updated_at
      boolean is_active
    }

    SYNC_CONNECTIONS ||--o{ CALENDARS : pulls
    CALENDARS {
      uuid id PK
      uuid connection_id FK
      uuid owner_account_id FK
      string name
      string color
      boolean read_only
      timestamptz created_at
      timestamptz updated_at
    }

    CALENDARS ||--o{ EVENTS : contains
    EVENTS {
      uuid id PK
      uuid calendar_id FK
      string uid                          %% iCalendar UID（ローカル生成可）
      text   summary
      text   description
      string location
      timestamptz dtstart
      timestamptz dtend
      string timezone
      text   rrule                        %% 反復ルール(原文格納)
      jsonb  exdates
      jsonb  rdates
      text   status                       %% CONFIRMED/TENTATIVE/CANCELLED
      timestamptz created_at
      timestamptz updated_at
      timestamptz last_modified_remote
    }

    EVENTS ||--o{ ATTENDEES : has
    ATTENDEES {
      uuid id PK
      uuid event_id FK
      string email
      string cn                           %% 表示名
      string role                         %% CHAIR/REQ-PARTICIPANT 等
      string partstat                     %% ACCEPTED/NEEDS-ACTION 等
    }

    EVENTS ||--o{ REMINDERS : has
    REMINDERS {
      uuid id PK
      uuid event_id FK
      string method                       %% display|email 等
      interval offset_before_start        %% 開始前オフセット
    }

    %% 外部IDとローカルIDの対応表（多リソース共通）
    SYNC_CONNECTIONS ||--o{ RESOURCE_MAPPINGS : uses
    CALENDARS ||--o{ RESOURCE_MAPPINGS : maps
    EVENTS ||--o{ RESOURCE_MAPPINGS : maps
    RESOURCE_MAPPINGS {
      uuid id PK
      uuid connection_id FK
      uuid local_id                       %% カレンダー/イベントのID
      string local_type                   %% "calendar" | "event"
      string remote_id                    %% 例: CalDAV パス/ETag+パス
      string remote_etag                  %% 衝突検出
      timestamptz last_synced_at
      unique (connection_id, local_type, remote_id)
    }

    %% 増分同期の位置情報（コネクション単位／リソース種別単位）
    SYNC_CONNECTIONS ||--o{ SYNC_CURSORS : keeps
    SYNC_CURSORS {
      uuid id PK
      uuid connection_id FK
      string resource_type                %% calendar|event
      string cursor                       %% Sync-Token/CTag/シーケンス
      timestamptz updated_at
      unique (connection_id, resource_type)
    }

    %% 同期実行と変更ログ
    SYNC_CONNECTIONS ||--o{ SYNC_RUNS : executes
    SYNC_RUNS ||--o{ CHANGE_LOG : writes
    SYNC_RUNS {
      uuid id PK
      uuid connection_id FK
      string trigger                      %% schedule|webhook|manual
      string status                       %% running|success|error
      text   error_message
      timestamptz started_at
      timestamptz finished_at
      int    created_count
      int    updated_count
      int    deleted_count
    }

    CHANGE_LOG {
      uuid id PK
      uuid sync_run_id FK
      string local_type                   %% calendar|event
      uuid local_id FK
      string op                           %% create|update|delete|conflict
      jsonb  diff                         %% 差分（前後スナップショット等）
      timestamptz logged_at
    }

    %% Webhook / Push 通知（対応プロバイダのみ）
    SYNC_CONNECTIONS ||--o{ WEBHOOK_SUBSCRIPTIONS : registers
    WEBHOOK_SUBSCRIPTIONS {
      uuid id PK
      uuid connection_id FK
      string channel_id
      string resource_id
      timestamptz expires_at
      string verify_token
      timestamptz created_at
    }

    %% 監査/端末
    DEVICES {
      uuid id PK
      uuid user_id FK
      string platform                     %% ios|android|web|desktop
      string push_token
      timestamptz created_at
      timestamptz last_seen_at
    }

    AUDIT_LOGS {
      uuid id PK
      uuid user_id FK
      string action                       %% login|connect|disconnect 等
      jsonb  meta
      timestamptz created_at
    }
```