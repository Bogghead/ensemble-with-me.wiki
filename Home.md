# Welcome to the ensemble-with-me wiki!

## Values

1. Make it easier for people to find others to ensemble with.
2. Never share peoples’ private information without their consent.

## Roadmap

### Now

1. Make it easy for people to find others to ensemble with

> 1. Visitors can immediately search for people to pair/ensemble with.
> - Default language to Java
> - Default location to something like the Browser identified time zone

> 2. Track contact information for each person.
>   - Handle
>   - Location (Some Equivalent of UTC Offset)
> 2. Track Experience Level With: Ensemble, TDD, Language, etc.
> 3. Tool preferences.
> 4. Language preferences.
> 5. Grant permission to make preferences available to the public or a “network”.
> 6. Enable locating of other person by account/username.

### Near

1. Slack integration for subscribers: [Invite User](https://api.slack.com/methods/admin.users.invite)
1. Keep a record of my ensemble experiences
2. Track Goals and the Contacts who can help me with accomplishing them.
3. Give advice to newcomers about how to establish their network
4. Helping people connect with people in others’ network who the person is a part of.

### Far

1. Be able for system to know "That guy Eddie was supposed to be here by now but he didn't show"
    - Be able to rate the pairing/ensemble experience by person:
      - Dependability - Do they show?
      - Language Competency Rating - How did you feel
1. A browser plugin to notify of matches, etc.

---

## Story Map

1. Initialize Project
   - [X]  Create initial NextJS app.
   - [X]  Publish initial NextJS app to GitHub.
   - [X]  Bring -2 code over to initial app so the thing in GitHub works.
   - [X]  Figure out how to get the GitHub Wiki stuff into IDE
     [Possible Help](https://github.com/vsch/idea-multimarkdown/wiki/Adding-GitHub-Wiki-to-IntelliJ-Project)
   - [X]  Publish initial NextJS app to Firebase.
   - [X]  Create minimally viable landing page (to drive all sorts of things).
   - [X]  Enable registration using email & password. 
   - (proposed test user email="bullwinkle@mands.com", password="moose2022")
   - [ ]  &larr; Enable capturing preferences.
   - (user can say what language they want to ensemble on)
   - [ ]  Add the ability to enter credentials and verify same.
   - [ ]  Externalize config of app to get …
   - [ ]  Create & use custom Favicon.
   - [ ]  Add a link to [Wikipedia mob programming page](https://en.wikipedia.org/wiki/Mob_programming)
     to the intro text.
   - [ ]  Create test project in Firebase, complete with its own external config.
2. Sign-Up
   1. Should allow registration with email/password.
3. Update Profile
   1. Should allow to set a "handle"
      * Possible Default: Random Adjective + Random Noun
   2. Should allow to set geographic location / timezone
   3. Should be able to set pair/mob preference (ensemble size?)
   4. Should be able to set natural/spoken language preference
   5. Should be able to set computer language preference
   6. Should be able to share contact details by choice.
      * Publicly?
      * With 'Friends'? (what is a Friend?)
4. Discovery
   1. Should be able to search for people to pair/mob with based on entered criteria, which default from preferences.
   2. Should be able to contact found persons without knowing their contact information.

# Personas

# Non-Functional Requirements
1. Store data in a format that is not time-zone-specific.
2. Data is presented in the format of the current users location.
