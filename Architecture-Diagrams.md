# Architecture Diagrams

The diagrams are defined using [Structurizr DSL](https://structurizr.com/dsl). Render them at [structurizr.com/dsl](https://structurizr.com/dsl) or with a local Structurizr Lite instance.

## System Context

![System Context](Context.png)

## Container View

![Container View](Container.png)

## Structurizr DSL Source

```
workspace "Anichron" "Self-hosted media flashback system"

    !identifiers hierarchical

model {
    user = person "User" "A person viewing their daily memories."

    ss = softwareSystem "Anichron" "The self-hosted memory engine." {
        web_frontend = container "Web Frontend" "Provides the UI and gallery." "Next.js / React"
        mobile_app = container "Mobile Application" "Mobile app for on-the-go memories." "TBD"

        api = container "API Application" "Handles 'On This Day' logic and file streaming." "ASP.NET Core / Minimal APIs"

        worker = container "Background Worker" "Scans NAS, extracts EXIF, and handles Intel QuickSync transcoding." ".NET Worker Service / FFmpeg"

        database = container "Database" "Stores file hashes, EXIF metadata, and proxy mappings." "PostgreSQL" "Database"
    }

    origin = softwareSystem "Original Storage" "The NAS hosting high-res photos/videos." "External"
    proxy = softwareSystem "Proxy Storage" "Fast local SSD storage for thumbnails and transcoded web-videos." "External"

    # Relationships
    user -> ss.web_frontend "Views memories via"
    user -> ss.mobile_app "Views memories via"

    ss.web_frontend -> ss.api "Requests memory batches from"
    ss.mobile_app -> ss.api "Requests memory batches from"

    ss.api -> ss.database "Queries metadata for 'On This Day'"
    ss.api -> proxy "Serves low-res thumbnails/videos from"
    ss.api -> origin "Serves original high-res files from (on demand)"

    ss.worker -> origin "Crawls and monitors"
    ss.worker -> proxy "Writes transcoded assets to"
    ss.worker -> ss.database "Persists metadata and file hashes to"
}

views {
    systemContext ss "Context" {
        include *
        autolayout lr
    }

    container ss "Container" {
        include *
        autolayout tb
    }

    styles {
        element "Element" {
            color white
        }
        element "Person" {
            background #116633
            shape person
        }
        element "External" {
            background #AFAFAF
        }
        element "Software System" {
            background #2D882D
        }
        element "Container" {
            background #3b7e3b
        }
        element "Database" {
            shape cylinder
        }
    }
}
```
