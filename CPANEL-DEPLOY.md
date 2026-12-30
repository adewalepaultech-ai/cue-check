# Cue Check — PHP + MySQL cPanel edition

This branch is a separate frontend build configured for the PHP/MySQL backend. The existing Supabase production version remains on the default branch.

## Build the frontend

Requirements: Node.js 20 or newer and npm.

```bash
npm install
npm run build
```

Upload the **contents** of the generated `dist/` folder into `public_html/` (not the dist folder itself). The frontend defaults to the same-origin API path `/cue-api/api.php`, so no API key or Supabase environment variables are needed.

## cPanel folder layout

```text
public_html/
  index.html
  assets/
  .htaccess
  cue-api/
    api.php
    config.php
    includes/
    database.sql
    reset-password.html
    .htaccess
```

Upload the PHP backend package into `public_html/cue-api/`. Copy `config.example.php` to `config.php`, then enter the MySQL database name, database username and password created in cPanel.

## Database setup

1. Create a MySQL database and database user in cPanel, and assign the user all privileges to that database.
2. Open phpMyAdmin and select the database you created.
3. Import the backend `database.sql`. If the SQL file begins with `CREATE DATABASE` and `USE cue_media_check`, remove those two statements before importing because cPanel has already created and selected the database.
4. Set the matching database credentials in `cue-api/config.php`.

## First administrator

Use the backend package's CLI-only `create-admin.php` script from the hosting terminal/SSH after configuring `config.php`. Do not expose this script as a public web page. Use the intended administrator email and a strong password. New staff registrations are pending until approved by an administrator.

## Password reset email

In `cue-api/config.php`, set `app_url` to the backend folder URL, for example `https://yourdomain.com/cue-api`, and set `mail_from` to an address configured for your domain. Configure cPanel email/SMTP delivery if PHP `mail()` is not delivered reliably.

## Important

- Use HTTPS for the domain so the PHP session cookie is secure.
- Keep `config.php` private; the backend package includes an Apache rule to block direct access.
- Upload the frontend and backend to the same domain to keep PHP session cookies same-origin.
- The frontend keeps PDF generation in the browser. The PHP API stores checks, checklist items, programs, settings and user approvals in MySQL.
- The 40% minimum readiness threshold is enforced by the backend and displayed in the frontend.
- This branch has not been deployed to your cPanel hosting. It is source code ready for you to build and upload.
