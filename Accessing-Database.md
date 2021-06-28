## Introduction

There are mainly two ways of accessing the database for our web application - **rails console** and **postgresql console**.

### Rails Console

1. Open up terminal.
2. Navigate to the project's directory.
3. Run `rails c`.
4. In the rails console, you can run `Event.all` to query all events and `User.all` for users.
5. To quit the console, run `exit`.

### PostgreSQL Console

1. Open up terminal.
2. Run `psql orbital_development`.
3. Run `\dt` to show tables.
4. To see the contents of a table, say 'events', run `select * from events;`.
5. To quit the psql prompt, run `\q`.