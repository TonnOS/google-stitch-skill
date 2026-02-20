---
name: google-stitch
description: Generate UI designs with Google Stitch API. Create projects, generate screens from text descriptions, and export HTML/CSS.
homepage: https://stitch.withgoogle.com
user-invocable: true
metadata:
  openclaw:
    requires:
      env:
        - STITCH_API_KEY
---

# Google Stitch Skill

Generate UI/UX designs using Google Stitch API.

## Setup

### Requirements

1. **Google Cloud Project** with Stitch API enabled
2. **API Key** stored in Bitwarden as "Google Stitch API key"
3. **gcloud CLI** (optional, for OAuth flow)

### Authentication

The Stitch API requires OAuth 2.0 or API Key authentication. The API key format is:
```
AQ.xxx...
```

## API Endpoints

Base URL: `https://stitch.googleapis.com/v1`

### Projects

- `GET /projects` — List all projects
- `POST /projects` — Create a new project
- `GET /projects/{projectId}` — Get project details

### Screens

- `GET /projects/{projectId}/screens` — List screens in project
- `POST /projects/{projectId}/screens:generate` — Generate UI from text prompt
- `GET /screens/{screenId}` — Get screen HTML/CSS

### Generation

- `POST /projects/{projectId}/screens:generate`
  - Request body: `{"prompt": "A modern dashboard with dark theme..."}`
  - Returns: Screen ID and generation status

## Usage Examples

### List Projects

```bash
curl "https://stitch.googleapis.com/v1/projects" \
  -H "x-goog-api-key: $STITCH_API_KEY"
```

### Create Project

```bash
curl -X POST "https://stitch.googleapis.com/v1/projects" \
  -H "x-goog-api-key: $STITCH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "My Project", "description": "UI design project"}'
```

### Generate Screen

```bash
curl -X POST "https://stitch.googleapis.com/v1/projects/{projectId}/screens:generate" \
  -H "x-goog-api-key: $STITCH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A landing page with hero section, features grid, and CTA"}'
```

## Workflow

1. **Create Project** (one-time setup)
2. **Generate Screens** with text prompts
3. **Fetch HTML/CSS** for implementation
4. **Iterate** with follow-up prompts

## Notes

- Generation takes 2-10 minutes
- API may require OAuth for some endpoints
- Store API key in Bitwarden, not in code