# pyform Plugin

Create professional forms on [pyform](https://pyform.app) directly from Claude, using natural language.

## What it does

Describe the form you need in plain language, and this plugin designs it and creates it automatically on your pyform account via API.

**Examples:**

```
/generate-form Customer satisfaction survey with NPS and open comments
/generate-form Registration form for a tech event with name, email, company, and workshop selection
/generate-form 360-degree feedback form for performance reviews
```

## Setup

### 1. Network access (Cowork only)

If you're using this plugin in Claude Cowork, an organization admin must allow network access to `pyform.app`:

**Organization Settings → Capabilities → Code execution** → add `pyform.app` to allowed domains.

### 2. Get your API Key

1. Go to your [pyform dashboard](https://pyform.app) → **Settings → API Keys**
2. Click **"New Key"** and copy it

### 3. Configure the key

```
/pyform-setup pyf_your_key_here
```

## Skills

| Skill | Description |
|-------|-------------|
| `/pyform-setup` | Configure your pyform API Key (one-time) |
| `/generate-form` | Create a form from a natural language description |

## Distribution

### As a marketplace (recommended for organizations)

Admins can add this marketplace from a GitHub repo:

**Organization Settings → Plugins → Add plugins → GitHub Sync** → point to this repo.

Users can then install the pyform plugin from the organization's plugin catalog.

### As a .plugin file (individual users)

Package and share:

```bash
cd pyform-plugin && zip -r pyform.plugin . -x "*.DS_Store" -x ".git/*"
```

Users install via **Cowork → Customize → Upload**.

### In Claude Code CLI

```bash
/plugin marketplace add owner/pyform-plugin
/plugin install pyform@pyform-marketplace
```

## Requirements

- A pyform account with an active subscription
- An API Key from your pyform dashboard
- Network access to `pyform.app` (see Setup step 1)

## License

MIT
