# Goal
Add functionalities to KU Polls, exclude sensitive configuration from the repository, further improve the look and experience of the application and automate tests using Continuous Integration.

# Features
1. A poll needs an end date or closing date, such that polls cannot be voted anymore after the date.
2. Users can directly go to the results of a poll from the homepage.
3. The application has a better look and user experience.
4. Administrators can edit polls' choices and modify ending dates.
5. Administrators can configure server's variables using an external file.

# Milestone
1. Application development - develop a web application with Django.
   1. Each poll has an end date which polls are closed after that date. (End date implementation, Model modification)
   2. Administrators can edit polls' choices and modify ending dates. (Admin page modification)
   3. Administrators can configure server's variables. (Config decoupling implementation)
2. UI/UX design - design UI/UX for a web application and implement into the project.
3. Code review - review, fix and document project's source code respecting style guides and standards.
4. Iteration 2 - completing iteration two with deployable application.

# Acceptance Criteria
1. Polls closing (not being able to vote) after the end date.
2. Links lead to correct pages.
3. All tests passing.
4. User experience is smoother than before.
5. User interface is more beautiful.
6. Everything works (deployable) on the `iteration2` branch and must be merged into master.

# Retrospective
*To be added*