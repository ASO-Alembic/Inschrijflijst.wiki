Inschrijflijst is a web app written in Django for the enrolment in activities for study association C.T.S.G. Alembic. This document documents the aims of the project, rough structure of the application and setup of the code.

Inschrijflijst aims to implement the following main features:

- Creation of events ("inschrijflijsten") by chairmen of committees
- Registration by users for these events
- Publicly visible overview of these events by all people, including event info, enrolled people

The application is built around the MVC (or, as Django calls it, MTV) pattern. The models and relations between them are as follows:

## Models

- The central concept is an **Event** ("inschrijflijst"). An Event is an activity by the study association that people should be able to enroll for. Events are associated by a certain Committee, which is 'owner' of that event.
- **Committees** can be viewed as user groups. Every Event is associated with the Committee that 'owns' it. Every Committee has exactly one chairman, which is the 'admin' for that Committee and is able to create and edit Events in the name of that Committee. Committees can also have multiple normal members, the purpose of which will be explained later.
- A **Registration** is a relation between a User and an Event. It records the enrolment of a certain User in an Event, including the relevant dates and extra information (explained later).
- Of course there is a **User** model, which speaks for itself.

## Views

## Forms

## Routing

## External connections

### LDAP

### Google Calendar

## Mailing