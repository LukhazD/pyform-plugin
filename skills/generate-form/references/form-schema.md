# pyform JSON Schema

Complete schema reference for the pyform API `POST /api/forms` endpoint.

## Payload Structure

```json
{
  "title": "string (required)",
  "description": "string (optional)",
  "fields": [
    {
      "id": "unique string (e.g., q_satisfaction, q_email)",
      "type": "one of the allowed types (see below)",
      "label": "visible question title",
      "description": "help text (optional)",
      "required": true | false,
      "placeholder": "string (optional)",
      "order": "integer starting from 0",
      "validation": {
        "minLength": "number (optional)",
        "maxLength": "number (optional)",
        "min": "number (optional)",
        "max": "number (optional)",
        "pattern": "regex (optional)",
        "fileTypes": ["mime/type (FILE_UPLOAD only)"],
        "maxFileSize": "bytes (optional)"
      },
      "options": [
        { "label": "Visible text", "value": "internal_value" }
      ]
    }
  ],
  "settings": {
    "isConversational": true,
    "showProgressBar": true,
    "allowMultipleSubmissions": true,
    "welcomeMessage": "string",
    "thankYouMessage": "string"
  }
}
```

## Allowed Field Types

| Type               | Usage                                        |
|--------------------|----------------------------------------------|
| `TEXT`             | Short text (name, city)                      |
| `EMAIL`           | Email address                                |
| `NUMBER`          | Numeric values                               |
| `PHONE`           | Phone number                                 |
| `URL`             | Web link                                     |
| `TEXTAREA`        | Long text (comments, feedback)               |
| `MULTIPLE_CHOICE` | Single choice (requires `options`)           |
| `CHECKBOXES`      | Multiple choice (requires `options`)         |
| `DROPDOWN`        | Dropdown list (requires `options`)           |
| `DATE`            | Date picker                                  |
| `FILE_UPLOAD`     | File upload                                  |
| `WELCOME`         | Welcome screen (always `order: 0`)           |
| `GOODBYE`         | Final screen (always last `order`)           |

## Design Rules

1. Start with `WELCOME` if the form has 3 or more questions.
2. End with `GOODBYE` if you started with `WELCOME`.
3. `options` is mandatory for `MULTIPLE_CHOICE`, `CHECKBOXES`, and `DROPDOWN`.
4. Use descriptive and unique `id`s (e.g., `q_satisfaction`, `q_email`).
5. Mark `required: true` only on essential fields.
6. Generate appropriate welcome and goodbye messages matching the form's context.
7. For surveys and feedback forms, use `isConversational: true` for a better user experience.

## Example: Customer Satisfaction Survey

```json
{
  "title": "Customer Satisfaction Survey",
  "description": "Help us improve our service with your feedback.",
  "fields": [
    {
      "id": "welcome",
      "type": "WELCOME",
      "label": "We'd love your feedback!",
      "description": "This survey takes about 2 minutes. Your responses are anonymous.",
      "required": false,
      "order": 0
    },
    {
      "id": "q_nps",
      "type": "MULTIPLE_CHOICE",
      "label": "How likely are you to recommend us to a friend or colleague?",
      "required": true,
      "order": 1,
      "options": [
        { "label": "0 - Not at all likely", "value": "0" },
        { "label": "1", "value": "1" },
        { "label": "2", "value": "2" },
        { "label": "3", "value": "3" },
        { "label": "4", "value": "4" },
        { "label": "5 - Neutral", "value": "5" },
        { "label": "6", "value": "6" },
        { "label": "7", "value": "7" },
        { "label": "8", "value": "8" },
        { "label": "9", "value": "9" },
        { "label": "10 - Extremely likely", "value": "10" }
      ]
    },
    {
      "id": "q_comments",
      "type": "TEXTAREA",
      "label": "Any additional comments?",
      "required": false,
      "placeholder": "Tell us what we can do better...",
      "order": 2,
      "validation": { "maxLength": 1000 }
    },
    {
      "id": "goodbye",
      "type": "GOODBYE",
      "label": "Thank you!",
      "description": "Your feedback helps us improve. We appreciate your time!",
      "required": false,
      "order": 3
    }
  ],
  "settings": {
    "isConversational": true,
    "showProgressBar": true,
    "allowMultipleSubmissions": false,
    "welcomeMessage": "Welcome! Share your experience with us.",
    "thankYouMessage": "Thanks for your feedback!"
  }
}
```
