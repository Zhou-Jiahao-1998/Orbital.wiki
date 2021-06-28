## Installation

### Pre-Requisites

Check that you have the following installed, tutorials can be found [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-ruby-on-rails-project-with-a-react-frontend):

- Git
- Node.js
- Ruby on Rails
- PostgreSQL

### Cloning a Local Copy

1. Open up terminal.
2. Run `git clone https://github.com/Zhou-Jiahao-1998/Orbital.git`.
3. Navigate to the project directory.
4. Run `yarn install` and `bundle install`.
5. Run `bundle exec rails s` to start local frontend server.

### How to access database

- Open up terminal.
- Run `psql orbital_development`.
- Run `\dt` to show tables.
- To see the contents of a table, say "events", run `select * from events;`.
- To quit the psql prompt, run `\q`.