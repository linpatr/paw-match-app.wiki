The `reset_db.js` script is a developer tool used to reset the project’s database during local development. It deletes the existing database, recreates it, and then reloads the schema and seed data so the database starts in a clean state.

This script is useful when testing database changes, fixing broken data, or setting up the project for the first time.

**When to use it**

This script should be used during local development when the database needs to be reset. It should not be used in a production environment.

**How it works**

The script loads environment variables from the .env file and reads the database connection details from DATABASE_URL. It connects to MySQL without selecting a database, drops the existing database if it exists, and then recreates it. After that, it runs the schema.sql file to create tables and the seed.sql file to insert initial data. All database connections are closed when the script finishes.
