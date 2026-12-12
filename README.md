# College Bus Website

The website uses a Node.js server with SQLite for local development and PostgreSQL for deployment. Set `DATABASE_URL` to use a persistent external database; bus routes and student accounts are then stored there, while authenticated students can search routes and admins can manage them.

## Run locally

1. Install Node.js 22.13 or newer.
2. In this folder, run `npm start`.
3. Open `http://localhost:3000` for the student website or `http://localhost:3000/admin.html` for the admin panel.
4. The initial admin password is `admin123`. For a custom password, set `ADMIN_PASSWORD` before starting the server.

## Student login

Students can create an account on the student website using their name, college roll number, and a password of at least 8 characters. They must log in to search bus routes. Student accounts are stored in the SQLite database with salted password hashes, and the login session expires after 8 hours. Roll numbers are case-insensitive.

Self-registration does not verify that a roll number belongs to an enrolled student. For a public deployment, add an institution-controlled verification or account-provisioning process before relying on student login to restrict access.

In PowerShell, you can set a password for the current terminal like this:

```powershell
$env:ADMIN_PASSWORD = "choose-a-strong-password"
npm start
```

If you forget the admin password, use the **Forgot password?** link on the admin login page for reset instructions. The password is managed through the server's `ADMIN_PASSWORD` environment variable:

- On Render, change it in the web service's Environment settings and redeploy.
- Locally, set it in the terminal and restart the server.

Only someone with access to the hosting or server settings can reset it.

## Deploy free on Render

1. Push this repository to GitHub.
2. In Render, choose **New + → Blueprint**, connect the repository, and deploy. Render reads `render.yaml`, creates a free web service, and generates a private `ADMIN_PASSWORD`.
3. Open the service's **Environment** settings to view or change `ADMIN_PASSWORD`. Use the deployed site's `/admin.html` page to manage bus routes. Students can register at the main page.

The `/healthz` endpoint is used by Render to check that the service is running. The app serves its frontend and API from the same Node.js service, so no separate static-site setup or CORS configuration is needed.

### Free-tier data storage

Render's free web service has an ephemeral filesystem, so its local SQLite file can be lost when the service is redeployed or its instance is replaced. To keep data between deploys on the free web service, connect a free PostgreSQL database:

1. Create a PostgreSQL project with a provider such as Neon and copy its connection string (use the provider's SSL-enabled connection string).
2. In Render, open the web service's **Environment** settings and add `DATABASE_URL` with that connection string. The Blueprint declares it as a value to enter manually.
3. Keep `ADMIN_PASSWORD` set to a strong value, save the environment changes, and redeploy. Production startup requires both values; without `DATABASE_URL`, the server will stop rather than silently save to an ephemeral SQLite file.
4. On first startup, the app creates the tables and seeds the sample bus routes if the database is empty. Later changes to routes and student accounts are stored in PostgreSQL.

The database provider's free tier has its own storage, compute, and availability limits; review its current terms and keep backups for important data. Existing records in the old SQLite database are not automatically copied to PostgreSQL. Locally, if `DATABASE_URL` is unset, the app continues to use `data/buses.sqlite`.

Keep database credentials in Render environment variables, never in source control.

The database file is created automatically and is excluded from source control. Back it up when running locally. Production startup refuses to use the default admin password.
