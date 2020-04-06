**1.Will there be any system admin that has a general control over the application. If so, what are the capabilities of the admin?**
> There is no need to implement a admin login system. You may have an admin panel for yourselves.

**2.Will there be any hierarchy between collaborators? For example some of them are project owners and the others are only contributors.**
> There will be an authority of project creator in terms change in project details such as state, description, milestone during the state of gathering other people into the project. Also during this gathering process, other team members will create a poll for change in project details. After the gathering state, project creator won't be an authority on the project, all changes will be done with poll.

**3.Will searching be done in any category, under a single search results list, or will the options be mandatory such as "search in projects", "search in users", "search in academic events".**
> Search will be done in users, projects or events. There will be also an advanced search mechanism including detailed filters. Also search will support a semantic search.

**4.Will there be any difference between creating a post and project? Should users create projects and posts separately?**
> No, post and project means the same. There won't be any additional post sharing system like a social media.

**5.Will there be any restriction in uploaded files into projects such as 1MB, 10MB, 1GB ?**
> Such restrictions can be set freely by you.

**6.Will users be logged in via other platforms such as "Login with Facebook, Linkedin, ResearchGate".**
> There should be sign up/sign in options with Google and a user may attach his/her profile with Google Scholar and ResearchGate accounts. There is no need to support other platforms such as Facebook and Linkedin.

**7. Will the project management done by a version control system like git or simultaneous document editing like google docs ?**
> You don't need to implement a version control system, users will handle tracking of files.

**8. Can a profile page be private in a way that details about the user only shown to his/her followers ?**
> Yes, users shall be able to set their profile pages public or private. If private is chosen, follow request must be sent to view the profile page.

**9. Will there be any versioning in projects such as semantic versioning ?**
> No, you don't need to implement such versioning system, milestones will be enough to track progress.