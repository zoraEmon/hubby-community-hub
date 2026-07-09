erDiagram
    USERS {
        UUID id PK
        Text email
        Text username
        Text first_name
        Text last_name
        Date birthdate
        Text country_region
        gender_type gender
        Timestamp created_at
    }
    
    USER_SKILLS {
        UUID id PK
        UUID user_id FK
        hobby_category hobby_tag
        skill_tier skill_level
    }
    
    MICRO_PROGRESS_LOGS {
        UUID id PK
        UUID user_id FK
        Text activity_description
        Integer duration_minutes
        Boolean is_completed
        Text media_url
        Timestamp created_at
    }
    
    VIBE_ROOMS {
        UUID id PK
        Text room_name
        hobby_category hobby_tag
        Text ambient_audio_url
        Integer current_focus_block
        Timestamp created_at
    }
    
    ROOM_PARTICIPANTS {
        UUID room_id FK
        UUID user_id FK
        Text current_task
        participant_status status
        Timestamp joined_at
    }
    
    RESOURCE_COLLECTIONS {
        UUID id PK
        UUID user_id FK
        Text title
        hobby_category hobby_tag
        Decimal rating
    }
    
    RESOURCES {
        UUID id PK
        UUID collection_id FK
        Text resource_type
        Text content_url
    }

    %% Relationships
    USERS ||--o{ USER_SKILLS : "declares"
    USERS ||--o{ MICRO_PROGRESS_LOGS : "logs"
    USERS ||--o{ ROOM_PARTICIPANTS : "joins"
    USERS ||--o{ RESOURCE_COLLECTIONS : "curates"
    
    VIBE_ROOMS ||--o{ ROOM_PARTICIPANTS : "hosts"
    RESOURCE_COLLECTIONS ||--o{ RESOURCES : "contains"