# Tinylinkr Site

Tinylinkr Site is a branded URL shortener platform designed for clean link sharing, custom aliases, private analytics, and polished link management.

It is built for teams, campaigns, creators, and product workflows that want:

- branded short links
- custom domains
- optional password protection
- link expiry controls
- admin management
- analytics and reporting

## Highlights

- Modern branded interface for homepage, login, and dashboard flows
- Link creation with custom aliases, expiry, descriptions, and passwords
- User authentication and admin setup
- API access for automated link workflows
- SQLite support by default, with optional database alternatives
- Local API docs served from `/docs`

## Tech Stack

- Node.js
- Express
- Handlebars
- Knex
- SQLite by default

## Local Development

Requirements:

- Node.js 20+
- npm 10+

Setup:

```powershell
npm install
npm run migrate
npm start
```

The app runs locally at:

```text
http://localhost:3000
```

## Environment

Create a local `.env` file based on `.example.env`.

Important values:

- `SITE_NAME`
- `DEFAULT_DOMAIN`
- `JWT_SECRET`
- `DB_CLIENT`
- `DB_FILENAME`

## Branding

Tinylinkr branding is customized through:

- `static/images`
- `static/manifest.webmanifest`
- `server/views`
- `static/css/styles.css`

## Deployment Notes

Before deploying:

1. Set your production domain in `DEFAULT_DOMAIN`
2. Replace the local development `JWT_SECRET` with a strong random value
3. Confirm `.env` is not committed
4. Run a final UI and link-flow check

## License

This project includes upstream open-source components under the MIT license. Keep the included [LICENSE](C:\Users\riyasingh94\Desktop\url-copy\kutt\LICENSE) file with the project.
