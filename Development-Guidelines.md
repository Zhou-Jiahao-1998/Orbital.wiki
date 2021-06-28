## Single Responsibility Principle

Common reusable frontend component should have its own separate classes under `app/javascript/components/commons`. Examples include:

* PageButtonGroup
* EventTypeButtonGroup
* EventCatalog

## Separation of Concerns Principle

Separate the code into distinct sections to achieve better modularity. For example:

* Under `app/javascript/components/NewEvent.tsx`, different input fields are separated into their own lambda functions

## Law of Demeter

A class should only have sufficient knowledge required for it to operate. For example:

* All classes under `app/javascript/components` should only receive props that will eventually be used.

## YAGNI Principle

Do not add unnecessary code. For example, we didn't.

## Brooks' Law

The additional communication overhead will outweigh the benefit of adding extra manpower, especially if done near a deadline. We plan to not add additional contributors.