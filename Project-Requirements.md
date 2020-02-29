## Glossary
* **Basic user** : The user who is registered to system which can have basic attributes of the platform.
* **Guest** : The user who is only be able to view the profiles that are public
* **History** : The combination of the posts the user was posting and the collaborations the user made.
* **Profile** : A page that shows the last activities, the works and collaborations of the certain user, and also which can be designed as the user pleases.
* **Work** : The work the user made, which can be papers, project etc.
* **Secure Enough Password** : Consists of at least six characters (and the more characters, the stronger the password) that are a combination of letters, numbers and symbols. 
* **Poster** : The one who posted the certain post.
* **Search** : Simple engine with which you can search for and find profiles and the projects.
* **Team** : A group of people who are working for the same goal, such as projects or papers.
* **Public** : The data about the one that can be seen by anyone.
* **Private** : The data about the one that can be seen only by the ones who is allowed.
* **Member** : A member of the team working on the same project.
* **Description** : The content describes the mechanism and the policy of the regarding project
* **Project Coordinator** : The members with the highest rank on a certain project, with adding or removing members.
* **Alpha** : The test releases of the project or paper
## 1. Functional Requirements
### 1.1. User Requirements
* #### 1.1.1.Guest User
  * **1.1.1.1.** Guests shall be able to register by directing them to the registration page
  * **1.1.1.2.** Guests shall be able to search papers or projects.
  * **1.1.1.3.** Guests shall be able to see project titles and read the papers or projects.
  * **1.1.1.4.** Guests shall be able to see profile pages to get info about  other profiles,but not be able to follow and message any registered user.
  * **1.1.1.5.** Guests shall not be able to comment any paper or project


* #### 1.1.2. Registration and Sign in
  * **1.1.2.1.**  Users shall be able to provide unique email address,secure enough password,full name of user.
  * **1.1.2.2.**  Users shall be able to register with their institution email for academic accounts.
  * **1.1.2.2.**  Users shall be able to sign up with their LinkedIn/Google/Facebook accounts.
  * **1.1.2.2.**  Users shall be able to sign in using an email addresses and a password.
  * **1.1.2.2.**  Users shall be able to agree to Terms of Service and Privacy Policy.
  * **1.1.2.2.**  Users shall be able to retrieve their password to their given e-mail, should they press the    button of "forgot your password”.

  
* #### 1.1.3. Academic Collaboration System
  * **1.1.3.1.** Users shall be able to post their paper ideas/topics to collaborate with other academicians.
  * **1.1.3.2.** Users shall be able to specify requirements for their academic collaboration posts.
  * **1.1.3.3.** Users shall be able to state their academic collaboration posts as public or private.
    * **1.1.3.3.1.** If it is public, any collaborator may request to join the team of authors.
    * **1.1.3.3.2.** If it is private, this post cannot be seen by the users but the creator of
the post can invite any academician to participate. 
* #### 1.1.4. Project Management System
  * **1.1.4.1.** Users shall be able to post projects to collaborate on and manage the project.
  * **1.1.4.2.** Users shall be able share and monitor the submission document, codes, and any other related materials for the projects they are collaborating on.
  * **1.1.4.3.** Users shall be able to state their project management posts as public or private.
    * **1.1.4.3.1.** If it is public, any collaborator may request to join the team of collaborators.
    * **1.1.4.3.2.** If it is private, the post cannot be seen by the users but the creator of
the post can invite any academician to participate.
* #### 1.1.5. Profile System
  * **1.1.5.1.** Users shall be able to edit profile information such as photo,personal info or email address.
  * **1.1.5.2.** Users shall be able to provide these informations manually or by linking their Google Scholar or ResearchGate accounts
    * **1.1.5.2.1.** Research area
    * **1.1.5.2.2.** Recent publications
    * **1.1.5.2.3.** Affiliation
  * **1.1.5.3.** Users shall be able to add ratings and comments to other users' profiles.
  * **1.1.5.4.** Users shall be able to set their information either private or public.
* #### 1.1.6. Platform
   * **1.1.6.1.** Users shall be able to embrace the related information about the upcoming conferences or journal
special issues, submission deadlines, and link to the CFP (call for papers) documents in this platform.
     * **1.1.6.1.1.** Team of authors shall be able to set the targeted conference/journal/project and manage the process accordingly.
     * **1.1.6.1.2.** The collaborators shall be able to track the deadline of submission, and the milestones set by the corresponding author (or the creator of the post).
   * **1.1.6.2.** Collaborators shall be able to access submission document or article simultaneously.
   * **1.1.6.3.** Users shall be able to share the result plots, the figures, codes, and any other content.
   * **1.1.6.4.** The platform shall support the W3C Activity Streams protocol so that the activities on the
platform are expressed as a stream.

* #### 1.1.7. Search
   * **1.1.7.1.** Users shall be able to search the available content within the platform if they are looking for something specific
   * **1.1.7.2.** Users shall be able to utilize the advanced search facility to search content concerning the research area, topic, scope and difficulty.
   * **1.1.7.3.** Users shall be able to search the related keywords of a paper.
      * **1.1.7.1.1.** Users shall be able to find related posts with regards to the tags
* #### 1.1.8. User Follow/View System
   * **1.1.8.1.** User Follow System:
   * **1.1.8.2.** User View System:
    * **1.1.8.1.1.** User shall be able to follow the ones with no private information by freely.
    * **1.1.8.1.2.** User shall only be able to follow the ones with private profile page by sending request.
    * **1.1.8.1.3.** User will be receiving notifications regarding the new posts by the users the user is following.
    * **1.1.8.1.4.** User shall be able to unfollow other users, for instance if the user is not interested in the regarding profile pages.
    * **1.1.8.1.5.** User shall be following the ones they desire to view regularly or with private content.
    * **1.1.8.2.1.** User shall be able to view the profiles the user is following or with public content.
    * **1.1.8.2.2.** User shall not be able to view the profiles with private content, should the user is not following.

* #### 1.1.9. Project Page:
   * **1.1.9.1.** Project Coordinator(s) shall be able to provide the information regarding project manually or by linking project's github 
    * **1.1.9.1.1.** Members 
     * **1.1.9.1.1.1** Basic member
     * **1.1.9.1.1.2** Project Coordinator 
    * **1.1.9.1.1.** Description 
    * **1.1.9.1.2.** Alpha(s)
  * **1.1.9.2.** Users shall be able to add ratings and comments to other users' profiles.
  * **1.1.9.3.** Users shall be able to set their information either private or public.
  * **1.1.9.4.** Page shall contain an area or a button to convey users' request.
### 1.2. System Requirements



   


## 2. Non-Functional Requirements
### 2.1.Performance Requirements
### 2.2.Security Requirements
  * #### 2.2.1  Limitation of purpose, data and storage
      * **2.2.1.1** Not allowed the processing of personal data outside the legitimate purpose for which the personal data was collected.
      * **2.2.1.2** Personal data shall be deleted once the legitimate purpose for which it was collected is fulfilled.
  * #### 2.2.2 Data Transfers
      * **2.2.2.1** The controller of personal data has the accountability to ensure that personal data is protected and GDPR requirements respected, even if processing is being done by a third party.
  * #### 2.2.3 Consent
      * **2.2.3.1** Intention to process personal data beyond the legitimate purpose for which that data was collected, a clear and explicit consent must be asked from the data subject.
### 2.3.Safety Requirements