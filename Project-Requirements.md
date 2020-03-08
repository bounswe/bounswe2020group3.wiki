## Table Of Contents
* [Glossary](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#Glossary)
* [1. Functional Requirements](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#1-Functional-Requirements)
  * [1.1 User Requirements](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#1-1-User-Requirements)
  * [1.2 System Requirements](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#1-2-System-Requirements)
* [2. Non-Functional Requirements](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#2-Non-Functional-Requirements)
  * [2.1 Performance Requirements](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#2-1-Performance-Requirements)
  * [2.2 Security Requirements](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#2-2-Security-Requirements)
  * [2.3 Safety Requirements](https://github.com/bounswe/bounswe2020group3/wiki/Project-Requirements#2-3-Safety-Requirements)


## <a name="Glossary"></a> Glossary
* **Basic user** : The user who is registered to the system which can have basic attributes of the platform.
* **Guest** : The user who is only able to view the profiles that are public
* **History** : The combination of the posts the user was posting and the collaborations the user made.
* **Profile** : A page that shows the last activities, the works and collaborations of the certain user, and also which can be designed as the user pleases.
* **Work** : The work the user made, which can be papers, projects, etc.
* **Secure Enough Password** : Consists of at least six characters (and the more characters, the stronger the password) that are a combination of letters, numbers, and symbols. 
* **Poster** : The one who posted a certain post.
* **Search** : Simple engine with which you can search for and find profiles and the projects.
* **Semantic Search** : Semantic search denotes search with meaning, as distinguished from lexical search where the search engine looks for literal matches of the query words or variants of them, without understanding the overall meaning of the query.
* **Team** : A group of people who are working for the same goal, such as projects or papers.
* **Public** : The data about the one that can be seen by anyone.
* **Private** : The data about the one that can be seen only by the ones who are allowed.
* **Member** : A member of the team working on the same project.
* **Description** : The content describes the mechanism and the policy of the regarding the project
* **Project Coordinator** : The members with the highest rank on a certain project, with adding or removing members.
* **Alpha** : The test releases of the project or paper
* **Following one** : Getting the recent activities of the one's on the user's feed, and to be able view the one's private information. To be able to follow one, either the one must have public info, or the user shall have his following request accepted. 



## <a name="1-Functional-Requirements"></a> 1. Functional Requirements
### <a name="1-1-User-Requirements"></a> 1.1. User Requirements
* #### 1.1.1.Guest User
  * **1.1.1.1.** Guests shall be able to register by directing them to the registration page.
  * **1.1.1.2.** Guests shall be able to search for  users, papers or projects.
  * **1.1.1.3.** Guests shall be able to see upcoming events, project titles and descriptions.
  * **1.1.1.4.** Guests shall be able to see public profile pages to get info about other profiles, but not be able to follow, message, comment or rate any registered user.
  * **1.1.1.5.** Guests shall not be able to comment or rate  any paper or project.
  * **1.1.1.6.** Guests shall not be able to send collaboration request to any paper or project.

* #### 1.1.2. Registration and Sign in
  * **1.1.2.1.**  Users shall  provide a unique email address, password, the full name of the user.
  * **1.1.2.2.**  Users shall be able to register with their institution email for academic accounts.
  * **1.1.2.3.**  Users shall be able to sign up with their LinkedIn/Google/Facebook accounts.
  * **1.1.2.4.**  Users shall be able to sign in using an email address and a password.
  * **1.1.2.5.**  Users shall be able to agree to Terms of Service and Privacy Policy.
  * **1.1.2.6.**  Users shall be able to retrieve their password to their given e-mail, should they press the button of "forgot your password”.

* #### 1.1.3. Collaboration on Projects
  * **1.1.3.1.** Users shall be able to post their paper/project ideas/topics to collaborate with other users.
  * **1.1.3.2.** Posters shall be able to set the stage of the post to "Seeking for Collaborators".
  * **1.1.3.3.** Users shall be able to specify requirements for collaboration on their posts.
  * **1.1.3.4.** Users shall be able to state their posts as public or private.
  * **1.1.3.5.** Users shall be able to send a collaboration request for a public post that is in the "Seeking for Collaborators" stage.
  * **1.1.3.6.** Posters shall be able to send an invitation to another user to contribute to the post they created that is in the "Seeking for Collaborators" stage.
  * **1.1.3.7.** Members shall be able to open a poll for inviting new users to collaborate on a post that is in the "Seeking for Collaborators" stage.
* #### 1.1.4. Project Management System
  * **1.1.4.1.** Users shall be able share and monitor the submission document, codes, and any other related file for the projects they are collaborating on.
  * **1.1.4.2.** Posters shall be able to add an event to the post with a description, date, link, location, submission deadline, and type.
  * **1.1.4.3.** Posters shall be able to add a milestone to the post with a description and date.
  * **1.1.4.4.** Posters shall be able to change the stage of the post.
  * **1.1.4.5.** Members shall be able to state what they are currently working on.
* #### 1.1.5. Profile System
  * **1.1.5.1.** Users shall be able to edit profile information such as photo, personal info or email address.
    * **1.1.5.1.1.** Photo(s)
    * **1.1.5.1.2.** Gender
    * **1.1.5.1.3.** Age
    * **1.1.5.1.4.** Interests
  * **1.1.5.2.** Users shall be able to provide these information manually or by linking their Google Scholar or ResearchGate accounts
    * **1.1.5.2.1.** Research area
    * **1.1.5.2.2.** Recent publications
    * **1.1.5.2.3.** Affiliation
    * **1.1.5.2.3.** Bio
    * **1.1.5.2.4.** Expertise
  * **1.1.5.3.** Users shall be able to add ratings and comments to other users' profiles.
  * **1.1.5.4.** Users shall be able to set their information either private or public to all users.
  * **1.1.5.5.** Users shall be able to report a complain about another user.
  * **1.1.5.6.** Users shall be able to follow/unfollow other users.

* #### 1.1.6. Platform
   * **1.1.6.1.** Users shall be able to embrace the related information about the upcoming conferences or journal
special issues, submission deadlines, and links to the CFP (call for papers) documents in this platform.
     * **1.1.6.1.1.** The team of authors shall be able to set the targeted conference/journal/project and manage the process accordingly.
   * **1.1.6.2.** Collaborators shall be able to access submission documents or articles simultaneously.
   * **1.1.6.3.** Users shall be able to share the result plots, the figures, codes, calendars, data sets and related texts.

* #### 1.1.7. Search
   * **1.1.7.1.** Users shall be able to search the available content such as events, papers, conferences within the platform if they are looking for something specific.
   * **1.1.7.2.** Users shall be able to utilize the advanced search facility to search for content concerning the research area, topic, scope, and difficulty.
   * **1.1.7.3.** Users shall be able to search for a paper or project that is only public, with related keywords.
   * **1.1.7.4.** Users shall be able to find related posts with regards to the title, tags, collaborators, type of posts/projects.
   * **1.1.7.5** Users shall be able to search for a paper or project with filter criteria such as due date, accessibility, state, type, collaborators.


* #### 1.1.8. Follow
   * **1.1.8.1.** Users shall be able to follow other users with public profile pages freely.
   * **1.1.8.2.** Users shall only be able to follow other users with private profile pages by sending requests.
   * **1.1.8.3.** Users should be receiving notifications regarding the new posts by the users the user is following.
   * **1.1.9.1.** Users shall be able to unfollow other users, for instance, if the user is not interested in the profile pages.
* #### 1.1.9. Profile Page  
   * **1.1.9.1.** Users shall be able to view the public profiles of other users.
   * **1.1.9.2.** Users shall be able to view the private profiles of other users if they are followed.
   * **1.1.9.3.** Users shall be able to add ratings and comments to other users' profiles.
   * **1.1.9.4.** Users shall be able to set their information either private or public.

* #### 1.1.10. Project Page:
   * **1.1.10.1.** Project Coordinator shall be able to provide the information regarding project manually or by linking the project's Github 
     * **1.1.10.1.1.** The coordinator shall be able to provide his/her project's title. 
     * **1.1.10.1.2.** The coordinator shall be able to provide his/her project's description.
     * **1.1.10.1.3.** The coordinator shall be able to provide his/her type of project that what project is for, such as conference, the project for an institution or journal.
     * **1.1.10.1.4.** The coordinator shall be able to provide his/her project's tags.
     * **1.1.10.1.5.** The coordinator shall be able to provide his/her project's due date.
     * **1.1.10.1.6.** The coordinator shall be able to provide his/her project's accessibility.
     * **1.1.10.1.7.** The coordinator shall be able to provide his/her project's state such as Seeking For Collaborators, In Progress.
     * **1.1.10.1.8.** The coordinator shall be able to provide his/her project's collaborators.



### <a name="1-2-System-Requirements"></a> 1.2. System Requirements
* #### 1.2.1. Search Engine
  *  **1.2.1.1** The system shall provide a search engine that supports basic and advanced search.
      * **1.2.1.1.1** Basic search shall support searching with name and tag.
      *  **1.2.1.1.2** Advanced search shall support searching with the institution, rating, and skills for the user; project stage, due date and linked event for projects; date, submission deadline, location and type for events.
  *  **1.2.1.2** Search engine shall support searching among user profiles, projects, and events.
    * **1.2.1.2.1** Search results shall include the public and followed profiles.
    *  **1.2.1.2.2** Search results shall include public projects.
  * **1.2.1.3** Search engine shall support semantic search.
    * **1.2.1.3.1** Related content about the search keywords shall be included in search results.
    
* #### 1.2.2. Recommendation
  * **1.2.2.1** System shall support a recommendation system to provide related content to users.
    * **1.2.2.1.1** Recommendation system shall be based on users' previous projects, interest areas, ratings, and skills.
    * **1.2.2.1.2** System shall recommend possible collaborators to project creators.
    *  **1.2.2.1.3** System shall provide possible project recommendations to users.
    
* #### 1.2.3 Notifications
  * **1.2.3.1** System shall provide notifications about user feeds and updates on projects and events.
    * **1.2.3.1.1** System shall notify users in case of follows, follow requests and ratings on their profiles.
    * **1.2.3.1.2** System shall notify users in case of project collaboration requests and updates on milestones, files and polls about collaborated projects. 
    * **1.2.3.1.3** System shall notify users in case of stage changes about followed and collaborated projects. 

* #### 1.2.4 Profile Page
  * **1.2.4.1** System shall provide personal profile pages to registered users.
  * **1.2.4.2** System shall ensure that private profile pages are displayed to followers.
  *  **1.2.4.3** System shall ensure that guest users can only view ten profile pages per day.
  *  **1.2.4.4** System should support fetching profile information from Google Scholar or ResearchGate.  

* #### 1.2.5 Project Structure
  * **1.2.5.1** Projects shall consist of stages "Open for collaborators", "In Progress", "Submitted to event", "Published".
  * **1.2.5.2** Projects should support stages "Cancelled", "Reopened".
  * **1.2.5.3** System shall provide a text editor to edit project files.
  * **1.2.5.4** System shall ensure that each uploaded file will be less than 5MB.
  * **1.2.5.5** System shall ensure that private projects are visible only to collaborators.
 ## <a name="2-Non-Functional-Requirements"></a> 2. Non-Functional Requirements
### <a name="2-1-Performance-Requirements"></a> 2.1.Performance Requirements
### <a name="2-2-Security-Requirements"></a> 2.2.Security Requirements
  * #### 2.2.1  Limitation of purpose, data and storage
      * **2.2.1.1** Not allowed the processing of personal data outside the legitimate purpose for which the personal data was collected.
      * **2.2.1.2** Personal data shall be deleted once the legitimate purpose for which it was collected is fulfilled.
  * #### 2.2.2 Data Transfers
      * **2.2.2.1** The controller of personal data has the accountability to ensure that personal data is protected and GDPR requirements respected, even if the processing is being done by a third party.
  * #### 2.2.3 Consent
      * **2.2.3.1** Intention to process personal data beyond the legitimate purpose for which that data was collected, a clear and explicit consent must be asked from the data subject.
### <a name="2-3-Safety-Requirements"></a> 2.3.Safety Requirements
### <a name="2-4-Platform-Requirements"></a> 2.4.Platform Requirements
   * **2.4.1.** The platform shall support the W3C Activity Streams protocol.