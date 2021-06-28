# Introduction

### Project Name

CCSPG Job Board

### Proposed Level of Achievement

Apollo 11

## Motivation

The Centre for Computing for Social Good & Philanthropy (CCSGP) is a new Centre set up in School of Computing (SoC), NUS since March 2021 to provide opportunities for students to cultivate students’ interest and abilities to advance social good. We want to build something like a job board for CCSGP where organizations can post their requirements/offerings and students who are looking for CIP projects and register their interest to get notifications whenever opportunities arise.

## Aim

To create a job board for student-led groups and organisations to post volunteer opportunities for students and alumni to participate.

## User Stories

1. Prof. Ben: We get requests for volunteers from different charities and NGOs from time to time. I need a platform to handle these requests.
2. Student groups: we want to reach out to students for volunteer opportunities, but there is no such common platform for us.
3. External organisations: We need to email the school for such requests and the school takes time to process. This is time consuming and we hope that we can have a more efficient way to do so.
4. Students: We want to look for good opportunities to volunteer but we do not know where to start. Having a common school platform will help us a lot.

# Features
A common job board for every user account to see. Accounts for the organisations to submit their requests for events. Admin accounts to oversee all the submissions from the registered organisations.

* Common job board
  * View all available events
  * View individual event with details
  * Sign up for the event using the link provided by the organisation
  * Search for the event with names and tags
  * Filter the events (e.g. tags, date)

* Normal user account
  * Sign up using email
  * View all events by the users
  * Submit new events for approval
  * Update the event
  * Receive outcome of the request with email

* Admin account
  * Manage all events
  * Approve/reject requests from normal users
  * Remove posting
  * Receive notification for pending events via email

Refer to the user [start guide](https://github.com/Zhou-Jiahao-1998/Orbital/wiki/Start) and [event workflow](https://github.com/Zhou-Jiahao-1998/Orbital/wiki/Event-Workflow) for more information.

# Project Timeline

### Mid June
* Email verification for sign up link
* Separate events page into multiple pages of 10 events
* Add administrator role and permissions to create new admin accounts

### Mid July
* Integration of workflow (Email notifications of event approval status)
* Add tag filter
* Add seed to generate events for testing
* User Guide
* Developer Guide

### Mid August
* Optimize UI/UX
  * Add search/filter bar
  * Activity log
  * Add help page
  * CSS and design of the user interface
  * User able to access a specific event page via link and log in (if required)
  * Add optional poster to event creation for telegram broadcasts
* More vigorous testing
  * User testing
  * Test suites via Jest
  * Eslint checkstyle
* More detailed documentation of the design
  * TsDoc for methods and fields
  * (Optional) API for event events (Yes, not a typo. Developers to be able to hook into a provided API to configure extra event handlers if needed)
* Enhance webpage security
  * Look into the use of [CanCanCan](https://github.com/CanCanCommunity/cancancan) to restrict http requests
  * Hide telegram bot token into Heroku's database

# Contributors

### Lee Zheng Han

* Worked as a graphics library developer in CP3108
* Frontend: ReactJS, HTML5, WebGL, ThreeJS
* Proficient in Javascript, Typescript, Java, Git
* Basic knowledge in CSS, SQL

### Zhou Jiahao

* Hosted [To-Do list](https://jiahaotodolist.herokuapp.com) with CRUD functionalities and taggings using react on rails
* Backend: Ruby on Rails, PostgreSQL
* Frontend: React, HTML, HTML erb, bootstrap
* Proficient in Python, Javascript, Java, Git
* Basic knowledge in Swift, C#, CSS