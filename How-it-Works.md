The `reset_db.js` script is a developer tool used to reset the project’s database during local development. It deletes the existing database, recreates it, and then reloads the schema and seed data so the database starts in a clean state.

This script is useful when testing database changes, fixing broken data, or setting up the project for the first time.

**When to use it**

This script should be used during local development when the database needs to be reset. It should not be used in a production environment.

**How it works**

The script loads environment variables from the .env file and reads the database connection details from DATABASE_URL. It connects to MySQL without selecting a database, drops the existing database if it exists, and then recreates it. After that, it runs the schema.sql file to create tables and the seed.sql file to insert initial data. All database connections are closed when the script finishes.


## Email Notifications

Paw Match can send email notifications to keep you updated on pets and shelters you care about.

### Setting Up Notifications

1. **Add your email address** — Register with an email address, or check that your profile shows one under **Account → Profile → Email**.
2. **Set your digest frequency** — Go to **Account → Notifications → Digest Frequency** and select **Immediately**. *(Daily, weekly, and monthly digests are not yet available.)*
3. **Enable the notification types you want:**
   - **Saved animal updates** — Get notified when a pet you favorited changes status (e.g. adopted, available).
   - **Adoption updates** — Get notified when a shelter you follow publishes a new post.

### When Emails Are Sent

| Event | Who gets notified | Preference required |
|---|---|---|
| Pet status changes to adopted or available | Users who favorited that pet | Saved animal updates + Immediately |
| Shelter publishes a new post | Users who follow that shelter | Adoption updates + Immediately |

### Notes

- You will only receive emails if your digest frequency is set to **Immediately**.
- All notification types are enabled by default for new accounts.
