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

### Local Hosting

1. Navigate to the project directory.
2. Run `yarn install` and `bundle install` to install the relevant node modules and gems.
3. Run `rails db:migrate` to create database with the required tables.
4. Run `bundle exec rails s` to start local frontend server.
5. Visit http://localhost:3000/ in any browser.

### Using Seed to Generate Events

A seed is provided for developers to generate multiple events at once. This is generally used for testing **page** and **event type** button groups' logic and style. To use it:

1. Navigate to the project directory.
2. Run `rails db:seed`.