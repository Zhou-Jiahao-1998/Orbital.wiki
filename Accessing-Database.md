## Introduction

There are mainly two ways of accessing the database for our web application - **rails console** and **postgresql console**. Both do not require a local instance of the server to be running, and works equally well depending on your language of preference.

### Rails Console

This method relies on Rail's [ActiveRecord](https://guides.rubyonrails.org/active_record_basics.html) interface. For the purpose of testing, the following information should be sufficient.

1. Open up terminal.
2. Navigate to the project's directory.
3. Run `rails c`.
4. In the rails console, you can run `Event.all` to query all events and `User.all` for users.
5. To quit the console, run `exit`.

### PostgreSQL Console

This method relies on basic knowledge of writing SQL statements. Refer [here](https://www.postgresql.org/docs/current/sql.html) for a more accurate documentation of SQL's syntax used by PostgreSQL.

1. Open up terminal.
2. Run `psql orbital_development`.
3. Run `\dt` to show tables.
4. To see the contents of a table, say 'events', run `select * from events;`.
5. To quit the psql prompt, run `\q`.