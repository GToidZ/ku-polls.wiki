# Goal
Add user authentication to KU Polls and change the app model from "anyone can vote freely" to "1 vote per 1 authenticated user."

# Features
1. Users with credentials can authenticate (login) to the application.
2. Guests can freely browse and see polls and their results but cannot vote.
3. Authenticated users can cast their vote on any polls but can vote once per poll.
4. A user can change their vote by selecting a new choice.
5. A user can change their vote only within a poll's timeframe.
6. When a user, revisit their answered polls, they see a selected radio button on the choice they have voted for, indicating their latest answer.
7. Administrators can create, edit and delete user credentials.

# Milestone
1. Application development - develop a web application with Django.
   1. Users can authenticate with the correct credentials. (Authentication implementation; migration)
   2. Only authenticated users can vote. (Authentication mixin)
   3. Administrators can create, edit, delete user credentials. (Admin page modification)
2. UI/UX improvement - improve UI/UX of the application.
3. Code review - review, fix and document project's source code respecting style guides and standards.
4. Iteration 3 - completing iteration three with deployable application.

# Acceptance Criteria
1. Application can be logged in with user credentials.
2. Only authenticated users can vote and change their votes.
3. All tests passing.
4. User interface after authentication implementation should keep the same look and feel.
5. Everything works (deployable) on the `iteration3` branch and must be merged into master.

# Retrospective
*To be added*