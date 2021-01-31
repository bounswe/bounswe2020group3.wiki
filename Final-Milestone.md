# Boğaziçi University CMPE451 Group 3 Milestone 3 Report

# Table of Contents

- [Final Project Assessment](#final-project-assessment)
- [Deliverables](#deliverables)
- [Work Done by Each Team Member](#work-done-by-each-member)
- [Tests](#tests)
- [API documentation](#api-documentation)
- [Requirements](#requirements)
- [Design documents](#design-documents)
- [User Manual](#user-manual)
- [System Manual](#system-manual)
- [Project plan](#project-plan)
- [Assessment of the customer presentation](#assessment-of-the-customer-presentation)
- [The code structure and group process](#the-code-structure-and-group-process)


# Final Project Assessment

During the planning and implementation of the project, we learned a lot as a team. At the beginning of this semester, we have lost 3 members and 6 new members have joined us. So, we started the semester with an adaptation process and fortunately, the members adapted to working as a team quickly. 

In terms of web development, we did not have a very experienced member. Therefore, nearly all of us learned the technology they use to implement the project, at the beginning of the semester by watching tutorials. We believe that we handled this step very smoothly and quickly started to develop our project. Moreover, it is very important that every team member learned a lot about web development and contributed to the final product. At the end of the semester, each of us has a tangible knowledge about either backend, or frontend, or android development.

At the end of the course, with the help of collaborative teamwork, we succeeded to implement our Academic Collaboration Platform, PaperLayer. Paperlayer is an online collaboration platform for academics, in which people can create new projects and write papers, while collaborating with other users and scholars. Moreover, in PaperLayer people can access public projects and keep track of the trends in their academic research area, search for co-authors for their research and follow upcoming events in academia such as conferences or journals.Fortunately, we have implemented all of the functionalities that we had in our requirements. Academics can join our platform and start to collaborate.

During the semester, we have learned a lot as a team. To begin with, we have seen the importance of project management. In terms of this, we scheduled inter-team meetings for planning formats of API calls to avoid needs for redesigning the request formats. Also, this semester was very teachful in terms of the software engineering best practices. Probably the most important and pleasant thing was we did not have even a single argument, we have taken all of our decisions in a peaceful way and in a friendly environment, so we believe that this made our decisions healthy.

All in all, we are proud and happy with our final product and teamwork experience.

# Deliverables

## Android Features

| Feature Name | Assignee | Work Done |
| ------------ | ------------ | ------------ |
| Displaying milestones in project detail page | Ramazan | Done |
| Inviting recommended people to a project | Mahir | Done |
| Displaying recommended projects | Mahir | Done |
| Displaying milestones of the user's projects | Mahir | Done |
| Displaying the events | Mahir | Done || Advanced Search | Ramazan | Done |
| Notifications | Yusuf | Done |
| Reporting other users | Yahya | Done |
| Feeds | Yusuf | Done |
| Displaying files of a project | Mahir | Done |
| Google scholar connection | Ramazan | Done |
| Accepting or rejecting incoming invites | Yahya | Done |
| Displaying users' ratings | Yusuf | Done |

## Frontend Features and Deliverables:

| Feature Name | Assignee | Work Done |
| ------------ | ------------ | ------------ |
| Terms of Services | Yunus | Done |
| Email Verification | Yunus | Done |
| Search for Guest Users | Mert | Done |
| Sorting and filter on Search | Mert | Done |
| Activity Feed | Mert | Done |
| File Upload System | Barış | Done |
| Report System | Yunus | Done|
| Notification System | Ahmet Emir| Done |
| Recommendation System | Ahmet Emir| Done |
| Google Scholar Account | Emirhan | Done |
| Collaborator Invites and Requests | Emirhan | Done |
| Collaborator Invites and Requests | Barış, Ahmet Emir, Yunus | Bug Fixing |
| Project Page | Barış, Ahmet Emir, Yunus, Emirhan | Bug Fixing |
| Profile Page | Emirhan, Ahmet Emir | Bug Fixing |
| Follow Request | Barış, Ahmet Emir, Yunus | Bug Fixing |
| Event Change on Project Edit Page | Yunus | Bug Fixing |

## Backend Deliverables

| Feature Name | Assignee | Work Done |
| ------------ | ------------ | ------------ |
| User & Project Recommendation System | Buse | Done |
| User & Project Recommendation System | Buse | Enchancements |
| Linking Google Scholar Profile | Buse | Fixing errors |
| Report System | Adil | Done |
| User Endpoints | Adil | Enhancements |
| Profile Endpoints | Adil | Enhancements |
| Comment System | Adil | Fixing errors |
| File System | Adil | Fixing errors |
| Activity Stream | Furkan | Done |
| Notification System | Furkan | Done |
| Search System | Ali Furkan | Enhancements |
| Login with Email | Ali Furkan | Done |
| Email Verification | Ali Furkan | Done |

# Work Done By Each Member
| Name       | Task             |
|-------------------|--------------------|
| Mahir Efe KAYA      | [Android] Implemented recommended projects view <br/> [Android] Implemented recommended users feature in invite view. <br/> [Android] Fixed the bug from doing many things onCreateView <br/> [Android] Implementing viewing files on project detail page|
| Ramazan Koç     | [Android] Implemented google scholar linking and publications <br/> [Android] Implemented search filter <br/> [Android] Implemented view milestones in project details <br/> [Android] Fixed bugs in Android project|
| Ahmet Emir Kocağa | [Frontend] Implemented notifications. <br/> [Frontend] Implemented recommendations.<br/>[Frontend] Fixed bugs.<br/>[Frontend] Helped other team members with their tasks and gave feedback to team members.<br/>[Frontend] Made design changes in the frontend.<br/>[General] Made the final milestone presentation of the frontend.<br/>[General] Wrote the project assessment part of the final milestone report.<br/>[General] Played an active role in group communication.|
| Yahya Bedirhan Pak      | [Android] Implemented user report system <br/> [Android] Fixed profile picture bug on invite page <br/> [Android] Implemented displaying projects that user is member instead of owner <br/> [Android] Implemented invitation accept/reject <br/> [Android] Made UI updates and bug fixes on several points of the application ([#680](https://github.com/bounswe/bounswe2020group3/pull/680)) |
| Furkan Cansever    | Implemented Activity Stream <br/> Fixed bugs with notification model and changed some notification test cases <br/> Reviewed the mail verification system |
| Buse Giledereli   | Fixed problems with Google Scholar linking <br/> Implemented recommendation mechanism for users and projects <br/> Sorted search results with recommendation order |
| Barış Başmak | [Front-End] Implemented the File Upload and Edit Page <br/> [Front-End] Fixed a bug in follow request accept and reject <br/> [Front-End] Implemented Guest User Enabling in the whole project <br/> [Front-End] Implemented pagination for projects in homepage <br/> [Front-End] Implemented profile navigation by clicking on project members <br/> [Front-End] Fixed a bug causing comments to not to be deleted <br/> [Front-End] Fixed a bug causing collaboration invites' initiators' names disappearing <br/> [Front-End] Fixed a visual bug with recommended project section <br/> [Front-End] Changed the Readme and made it clearer <br/> [General] Wrote the customer presentation assessment for the milestone report|
| Ali Furkan Budak | - Added project_tag filter to search as mentioned in the requirements.<br/>- Added project_event_title filter to search. Returns projects with a linked event whose title case-insensitively contains the given string.<br/>- Implemented login with email. User can log in using email or username<br/>- Reimplemented email verification by using a third party API ([SendGrid](https://sendgrid.com/)). Because Google was blocking our domain from sending emails.<br/> |
| Adil Numan Çelik  | [Backend] Implemented report functionality.  <br/>  [Backend] Implemented getting a user using username  <br/>  [Backend] Fixed a bug that occurred while creating a comment <br/> [Backend] Fixed a bug that occurred while listing comments and files <br/> [Backend] Updated profile endpoints so they return number of raters of a user. |
|Ahmet Mert Tahran| [Front-End] Implemented Search page <br/> [Front-End] Implemented sort and filter options on search page <br/> [Front-End] Implemented Activity Stream on home page<br/> [Front-End] Implemented showing project details on search page <br/> [Front-End] Fixed a bug that Username on profile bar do not show <br/> [Front-End] fixed a bug related pagination on homepage|
| Emirhan Yasin Cetin  | [Front-End] Implemented sending a collaboration request enhancement in project page. <br/> [Front-End] Implemented accepting and rejecting a collaboration request in project page.  <br/> [Front-End] Implemented sending a collaboration invite to a user enhancement in project page. <br/> [Front-End] Implemented accepting and rejecting a collaboration invite enhancement to profile page.  <br/> [Front-End] Implemented showing publications from user's google scholar account to profile page. <br/> [Front-End] Fixed a bug that couses problems in the functions for project members.  <br/> [Front-End] Fixed some visual bugs in project and profile pages. <br/>  |
| Yusuf Bayam | [Android] Implemented notification feature.  <br/>  [Android] Implemented feed(activity stream) feature. <br/>  [Android] Implemented profile rating display on profile page. <br/> [Android] Solved merge conflicts. <br/>|
| Yunus Kardaş  | [Frontend] Designed Terms of Conditions Page <br/> [Frontend] Integrated Terms of Conditions Page on Register Page <br/> [Frontend] Email verification control on Login Page <br/> [Frontend] Designed and Integrated User Report System in Profile Page <br/> [Frontend] Bug Fixed in Project Edit Page about Event Change <br/>[Frontend] Bug Fixed in Collaboration Invite with Barış and Ahmet Emir <br/> [Frontend] Bug Fixed in Google Scholar Integration with Barış and Ahmet Emir |


# Tests

| Member         | Feature                     | Commit SH      |
|----------------------|--------------------------------------|-------------|
| Ahmet Emir Kocaaga         | Profile                               | 68948c92d52b9722f5fed4edb1c296741642dc9c    |
| Ahmet Emir Kocaaga | Project                                | 68948c92d52b9722f5fed4edb1c296741642dc9c |
| Ahmet Emir Kocaaga| Follow                            | dac992d12a6115b3a27e2a0a1720ff75adc376ff   |
| Ahmet Emir Kocaaga     | Follow Request                            | dac992d12a6115b3a27e2a0a1720ff75adc376ff    |
| Furkan Cansever   | Milestone                           | fa8277f4c662b4fb3ed927767c12cbfebebd5e60    |
| Furkan Cansever     | Notification                            | 6531d0806a0885ab1f3502861ac5bd98d133ce1d    |
| Furkan Cansever     | Activity Feed | 89f36ddd28f29b200f638a5214f6771ebdeacc84 |
| Buse Giledereli     | Milestone test                                   | 8454270f6433180f3a13df6642d935e9150f86a3    |
| Buse Giledereli     | Collaboration request                            | 27d467e1f489562426e4ebebc9d13333d60190d7    |
| Buse Giledereli     | Collaboration invite                             | a86b789be2170d8e362dcce176afc4111bb08316    |
| Buse Giledereli     | Collaboration permissions                        | 7e3c6b791f67483088816c471499e240754cacc8    |
| Buse Giledereli     | Project creation test                            | 8c54bbf2e0ba242a39639303a956e8c86e84df29    |
| Buse Giledereli     | Google Scholar Linking                           | 69693fbed4a57207291250c0f4c0d783a96aa50b    |
| Buse Giledereli     | Recommendation                           | 5dd4112c2ff24e57081b5e8b874cd47c670020ca    |
| Adil Numan Çelik     | File Upload and View (Removed Temporarily) | bd242563f0d9644afe9a3d891b466518dcd0a3e4   |
| Ali Furkan Budak | Updating File Tests to work with new features | faaba03e76f349b884156e59a51657e0b425d4ba

# Activity stream implementation & W3C standard compliance 

For the activity stream, we used a third-party API called [Stream](https://getstream.io) that is scalable & fast API for building social networks, activity feeds,activity streams and chat apps.In the most basic sense, an "Activity" is a semantic description of an action. It is the goal of this specification to provide a JSON-based syntax that is sufficient to express metadata about activities in a rich, human-friendly but machine-processable and extensible manner. [Activity Stream 2.0](https://www.w3.org/TR/activitystreams-core/)  specification details a model for representing potential and completed activities using the JSON format.This API supports this specification and we used it in our app.

### Basic activity with some additional detail (Activity Stream 2.0)

```bash
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "Martin added an article to his blog",
  "type": "Add",
  "published": "2015-02-10T15:04:55Z",
  "actor": {
   "type": "Person",
   "id": "http://www.test.example/martin",
   "name": "Martin Smith",
   "url": "http://example.org/martin",
   "image": {
     "type": "Link",
     "href": "http://example.org/martin/image.jpg",
     "mediaType": "image/jpeg"
   }
  },
  "object" : {
   "id": "http://www.test.example/blog/abc123/xyz",
   "type": "Article",
   "url": "http://example.org/blog/2011/02/entry",
   "name": "Why I love Activity Streams"
  },
  "target" : {
   "id": "http://example.org/blog/",
   "type": "OrderedCollection",
   "name": "Martin's Blog"
  }
}
```

While implementing, I created two groups that are **feed** and **timeline**. Every user has a feed and this feed contains his/her activities and every user also has a timeline and this timeline shows activities of users he/she followed. There are five endpoints for activity streams. The ‘feeds’ gets all activities of the user. The ‘feeds/followers’ get which users you followed. The ‘feeds/timeline’ get all activities of users he/she followed. The ‘feeds/unfollow’ unfollows the activities of the user you followed, so you see any activities of that user anymore. The ‘feeds/id’ deletes any activities of the user.

### Activities from Paperlayer
```bash
[{
      "actor": "jane_doe",
      "rating": {
        "from_user": {
          "id": 1,
          "username": "jane_doe"
        },
        "id": 1,
        "to_user": {
          "id": 2,
          "username": "mehmet"
        },
        "rating": 10
      },
      "foreign_id": "rating:1",
      "id": "244d303e-5db8-11eb-92ca-12d73b08236b",
      "object": "1",
      "origin": "user:1",
      "target": "",
      "time": "2021-01-23T20:18:22.933613Z",
      "type": "mehmet",
      "verb": "rated mehmet 10 stars"
    },
{
      "actor": "jane_doe",
      "comment": {
        "from_user": {
          "id": 1,
          "username": "jane_doe"
        },
        "id": 1,
        "to_user": {
          "id": 2,
          "username": "mehmet"
        },
        "comment": "Harika biri"
      },
      "foreign_id": "comment:1",
      "id": "244d303e-5db8-11eb-92ca-12d73b08236b",
      "object": "1",
      "origin": "user:1",
      "target": "",
      "time": "2021-01-23T20:18:22.933613Z",
      "type": "comment",
      "verb": "commented mehmet"
    },
]
```
## 
# API documentation

You can reach the final version of PaperLayer API Documentation from [here](https://github.com/bounswe/bounswe2020group3/blob/master/deliverables/api-documentations/api-documentation-v3(final).pdf)

# Requirements

## <a name="Glossary"></a> Glossary
* **Guest User** : The user who is only able to view the profiles that are public
* **Registered User** : The user who is registered to the system. **User** in the rest of glossary and requirements imply registered user.
* **Project Creator (Poster)** : The user who created a certain project.
* **Member** : Users that collaborate on a certain project.
* **Team** : A group of members.
* **Teammate** : The relation between two members.
* **Project Coordinators** : Members with the highest rank on a certain project.
* **Profile Page** : A page that stores information about a certain user.
* **Workspace** : The environment where members perform collaboration within a project.
* **Description** : The content describes the mechanism and the policy of the regarding the project
* **File** : The material that is a part of a certain project.
* **Search Engine** : A search tool which guests and users search content with keywords. Also contains advanced search with filters.
* **Semantic Search** : Semantic search denotes search with meaning, as distinguished from lexical search where the search engine looks for literal matches of the query words or variants of them, without understanding the overall meaning of the query.
* **Filter** : Detailed search criterion used in advanced search.
* **Event** : Journal submission activities, academic conferences, funded projects (e.g [Tubitak Projects](https://www.tubitak.gov.tr/tr/destekler/akademik/ulusal-destek-programlari) ).
* **Custom Event** : Events that created by users.
* **Public** : The content that can be reached by anyone.
* **Private** : The content that can be reached only by the ones who are allowed.
* **Secure Enough Password** : Consists of at least six characters (and the more characters, the stronger the password) that are a combination of letters, numbers, and symbols. 

## <a name="1-Functional-Requirements"></a> 1. Functional Requirements
### <a name="1-1-User-Requirements"></a> 1.1. User Requirements
* #### 1.1.1.Guest User
  * **1.1.1.1.** Guests shall be able to register to the system.
  * **1.1.1.2.** Guests shall be able to search for  users, papers or projects.
  * **1.1.1.3.** Guests shall be able to see upcoming events, project titles and descriptions.
  * **1.1.1.4.** Guests shall be able to see public profile pages.
 
* #### 1.1.2. Registration and Sign in
  * **1.1.2.1.**  Users shall be able to register with a unique e-mail address, password, and full name.
  * **1.1.2.2.**  Users should be able to sign up with their Google accounts.
  * **1.1.2.3.**  Users shall be able to sign in using an email address and a password.
  * **1.1.2.4.**  Users shall be able to agree to Terms of Service and Privacy Policy while registering.
  * **1.1.2.5.**  Users shall be able to reset their forgotten password.
  * **1.1.2.6.**  A verification email shall sent to users after they sign up.

* #### 1.1.3. Project Creation and Gathering
  * **1.1.3.1.** Users shall be able to post their paper/project ideas/topics to collaborate with other users.
  * **1.1.3.2.** Posters shall be able to set the state of the post to "Seeking for Collaborators".
  * **1.1.3.3.** Users shall be able to specify requirements for collaboration on their posts.
  * **1.1.3.4.** Users shall be able to state their posts as public or private.
  * **1.1.3.5.** Users shall be able to send a collaboration request for a public post that is in the "Seeking for Collaborators" state.
  * **1.1.3.6.** Posters shall be able to send an invitation to another user to contribute to the post they created that is in the "Seeking for Collaborators" state.
  * **1.1.3.7.** Members shall be able to create a suggestion for inviting new users if the project is in "Seeking for Collaborators" state. 
* #### 1.1.4. Project Development
  * **1.1.4.1.** Users shall be able to share and monitor the submission document, codes, and any other file for the projects they are collaborating on.
  * **1.1.4.2.** Posters shall be able to add a custom event to the post with a title, description, date, link, location, submission deadline, and type.
  * **1.1.4.3.** Posters shall be able to add a milestone to the post with a description and date.
  * **1.1.4.4.** Posters shall be able to change the state of the post.
  * **1.1.4.5.** Posters shall be able to link an existing event to their project.
  * **1.1.4.6.** Members shall be able to determine and specify the requirement of the project that they are assigned to.
* #### 1.1.5. Profile System
  * **1.1.5.1.** Users shall be able to edit their profile information.
    * **1.1.5.1.1.** Users shall be able to change or add new photos for their profiles
    * **1.1.5.1.2.** Users shall be able to change their shown biological gender with one of the given next: 'male','female','do not want to share'
    * **1.1.5.1.3.** Users shall be able to decide whether to give the information of their age or not
    * **1.1.5.1.4.** Users shall be able to share their interests unrelated to their academic profession such as cosmology, astrology in their profiles.
  * **1.1.5.2.** Users shall be able to provide the information regarding expertise, bio, affiliation, recent publications, research area manually or by linking their Google Scholar or ResearchGate accounts
  * **1.1.5.3.** Users shall be able to add ratings and comments to their current or previous teammates.
  * **1.1.5.4.** Users shall be able to set their information either private or public to all users.
  * **1.1.5.5.** Users shall be able to be report other user profiles for these reasons: Disturbing other users, Sharing unrelated or disturbing posts, Spam, Fake Profile, Stolen Account .
  * **1.1.5.6.** Users shall be able to decide whether it shall appear or be hidden on the profile page's certain sections: Bio, Age, Gender, Affiliations

* #### 1.1.6. Search
   * **1.1.6.1.** Guests and users shall be able to search events, projects and other users with the search engine.
   * **1.1.6.2.** Users shall be able to utilize the advanced search facility to customize the search with filters.
   * **1.1.6.3.** Users should be able to sort search results 
     * **1.1.6.3.1** Users should be able to sort user-related search results with these criteria: alphabet order, connection with common teammates, rating.
     * **1.1.6.3.2** Users should be able to sort project-related search results with these criteria: alphabet order, relation with users' interest.
     * **1.1.6.3.3** Users should be able to sort event-related search results with these criteria: alphabet order, date, submission deadline.



* #### 1.1.7. Follow
   * **1.1.7.1.** Users shall be able to follow other users with public profile pages.
   * **1.1.7.2.** Users shall be able to send follow requests for private profile pages.
   * **1.1.7.3.** Users with private profile pages shall be able to accept or decline the following requests.
   * **1.1.7.4.** Users shall be able to keep track of the activities that belong to the followed users and collaborators.
   * **1.1.7.5.** Users shall be able to unfollow other users.


* #### 1.1.8. Project Page:
   * **1.1.8.1.** Project Coordinator shall be able to provide the information regarding project manually.
     * **1.1.8.1.1.** The coordinator shall be able to provide the title of project. 
     * **1.1.8.1.2.** The coordinator shall be able to provide the description of project.
     * **1.1.8.1.3.** The coordinator shall be able to provide the type of project that what project is for, such as conference, the project for an institution or journal.
     * **1.1.8.1.4.** The coordinator shall be able to provide the tags of project.
     * **1.1.8.1.5.** The coordinator shall be able to provide the due date of project.
     * **1.1.8.1.6.** The coordinator shall be able to provide the accessibility of project.
     * **1.1.8.1.7.** The coordinator shall be able to provide the state of project such as Open For Collaborators or Seeking For Collaborators, In Progress.
     * **1.1.8.1.8.** The coordinator shall be able to add people to the collaborators of project.
   * **1.1.8.2.** Those who're not collaborators can view the project's public information



### <a name="1-2-System-Requirements"></a> 1.2. System Requirements
* #### 1.2.1. Search Engine
  * **1.2.1.1** The system shall provide a search engine that supports basic and advanced search.
      * **1.2.1.1.1** Basic search shall support searching with name and tag.
      * **1.2.1.1.2** Advanced search shall support searching with the institution, rating, and skills for the user; project stage, due date and linked event for projects; date, submission deadline, location and type for events.
  * **1.2.1.2** Search engine shall support searching among user profiles, projects, and events.
    * **1.2.1.2.1** Search results shall include the public and followed profiles.
    * **1.2.1.2.2** Search results shall include public projects.
  * **1.2.1.3** Search engine shall support semantic search.
    * **1.2.1.3.1** Semantically related content about the search keywords shall be included in search results.
    
* #### 1.2.2. Recommendation
  * **1.2.2.1** System shall support a recommendation system to provide related content to users.
    * **1.2.2.1.1** Recommendation system shall be based on users' previous projects, interest areas, ratings, and skills.
    * **1.2.2.1.2** System shall recommend possible collaborators to project creators.
    * **1.2.2.1.3** System shall provide possible project recommendations to users.
    
* #### 1.2.3. Notifications
  * **1.2.3.1** System shall provide notifications about user feeds and updates on projects and events.
    * **1.2.3.1.1** System shall notify users in case of follows, follow requests and ratings on their profiles.
    * **1.2.3.1.2** System shall notify users in case of project collaboration requests and updates on milestones, files and polls about collaborated projects. 
    * **1.2.3.1.3** System shall notify users in case of stage changes about followed and collaborated projects. 

* #### 1.2.4. Profile Page
  * **1.2.4.1** System shall ensure that private profile pages are displayed to followers.
  * **1.2.4.2** System shall provide necessary mechanism for users to link their profile page with Google Scholar or ResearchGate.  

* #### 1.2.5. Project Structure
  * **1.2.5.1** Projects shall consist of stages "Open for collaborators", "In Progress", "Submitted to event", "Published".
  * **1.2.5.2** Projects should support stages "Cancelled", "Reopened".
  * **1.2.5.3** System shall provide a text editor to edit project files.
  * **1.2.5.4** System shall support an upload file functionality for the files that are less than 5MBs.
  * **1.2.5.5** System shall make private projects to be visible by only the collaborators.
* #### 1.2.6. Project Page
  * **1.2.6.1** System shall provide a project page to the collaborators to be viewed by all the users in the system. 
  * **1.2.6.2** System shall ensure that project's private information isn't shown to those who are not collaborators.
  * **1.2.6.3** System shall ensure that guest users can not collaborate or request collaboration.
  * **1.2.6.4** System shall provide necessary mechanism for users to link their profiles with the project. 
 ## <a name="2-Non-Functional-Requirements"></a> 2. Non-Functional Requirements
### <a name="2-1-Performance-Requirements"></a> 2.1.Performance Requirements
  * **2.1.1.**  Respond times should be less than 3 seconds.
  * **2.1.2.**  The system should work 7/24 with no more than 1% downtime.
### <a name="2-2-Legal Constraints"></a> 2.2.Legal Constraints
  * **2.2.1.**  Not allowed the processing of personal data outside the legitimate purpose for which the personal data was collected.
  * **2.2.2.** Personal data shall be deleted once the legitimate purpose for which it was collected is fulfilled.
  * **2.2.3.** The controller of personal data has the accountability to ensure that personal data is protected and GDPR requirements respected, even if the processing is being done by a third party.
  * **2.2.4.** Intention to process personal data beyond the legitimate purpose for which that data was collected, a clear and explicit consent must be asked from the data subject.
### <a name="2-3-Security-Requirements"></a> 2.3.Security Requirements
  * **2.3.1.**  System should store hashed passwords.
  * **2.3.2.**  System objects should be encrypted with MD5.
  * **2.3.3.**  System should use HTTPS Protocol.
  * **2.3.4.**  System should be backed up to AWS at the end of each day.
### <a name="2-4-Portability-Requirements"></a> 2.4.Portability Requirements
   * **2.4.1.** Mobile Application should support Android 6 or later.
   * **2.4.2.** Mobile Browsers shall redirect to the mobile application.
   * **2.4.3.** Web Application should support Chrome, Firefox, Safari or Opera.
### <a name="2-5-Implementation-Requirements"></a> 2.5.Implementation-Requirements
   * **2.5.1.** The application should be dockerized.
   * **2.5.2.** The implementation of the system should follow W3C standards and W3C Activity Streams Protocol.
   * **2.5.3.** There shall be a web platform and a native Android application that supports the same functionalities.
   * **2.5.4.** The color designs of the platform will be made to improve the experience of color-blind people.

# Design Documents

We haven't changed our mockups. You can see them here: [https://github.com/bounswe/bounswe2020group3/wiki/Mockups](https://github.com/bounswe/bounswe2020group3/wiki/Mockups)

We haven't changed our use-case diagrams. You can see it here: [https://github.com/bounswe/bounswe2020group3/wiki/Use-Case-Diagram](https://github.com/bounswe/bounswe2020group3/wiki/Use-Case-Diagram)

We've updated our class diagram and uploaded to the wiki page. Since it's a huge image and hard to read without zoom in, we don't include the image here. Red text shows updated fields and methods. We've updated them according to the needs of the updated requirements and feedback from the customer. Here you can see the latest version of the class diagram: [https://github.com/bounswe/bounswe2020group3/wiki/Class-Diagram](https://github.com/bounswe/bounswe2020group3/wiki/Class-Diagram)

We haven't changed our sequence diagrams. You can see it here: [https://github.com/bounswe/bounswe2020group3/wiki/Sequence-Diagrams](https://github.com/bounswe/bounswe2020group3/wiki/Sequence-Diagrams)

# User Manual

You can visit the [web-manual](https://github.com/bounswe/bounswe2020group3/blob/master/deliverables/User-Manual-Web.pdf) to see the web version of the user manual and [android-manual](https://github.com/bounswe/bounswe2020group3/blob/master/deliverables/PaperLayer_Android_User_Manual.pdf) to see the Android version


# System Manual

## Backend With Docker
- Unzip [this](https://github.com/bounswe/bounswe2020group3/blob/master/deliverables/paperlayer.zip). <br/>
- Open terminal change folder to paperlayer and execute: <br/>

```bash
docker-compose up -d --build
```

- This will build backend and frontend. <br/>
- Then execute following command to run backend on localhost port 8000 and frontend on localhost port 5000: <br/>

```bash
docker-compose up
```
## Backend Without Docker
### How to build and run on local
- Clone repository <br/>
- Open terminal and change folder to ..\bounswe2020group3\backend <br/>
- Execute following command on terminal to install dependencies: <br/>
```bash
poetry install
```
- Execute following command on terminal to open poetry shell: <br/>

```bash
poetry shell
```
- Install PostgreSql in your computer and set up our database instance using [this file](https://github.com/bounswe/bounswe2020group3/blob/master/backend/db-dumps/paperlayerdb.sql) . <br/>

- Execute following commands to migrate databse: <br/>
```bash
python manage.py makemigrations
python manage.py migrate
```

### Configuration
Paperlayer needs  some information stored in environment variables for some opreations.   <br/>
- Create following environment variables for database: <br/>

‘DJANGO_ENV’ <br/>
'NAME' <br/>
'USER' <br/>
'PASSWORD' <br/>
'HOST' <br/>
'PORT’ <br/>

- Following environment variables are necessary for some features but not mandatory for server to run: <br/>
<br/>
EMAIL_HOST_PASSWORD : Password of e-mail account that Paperlayer uses. <br/>
AWS_ACCESS_KEY_ID : Access key id to Amazon AWS S3 bucket that stores files uploaded by users. <br/>
AWS_SECRET_ACCESS_KEY : Secret key of Amazon AWS S3 bucket that stores files uploaded by users. <br/>
STREAM_API_KEY :  Api key for getstream activity stream [api](https://getstream.io/). <br/>
STREAM_API_SECRET : Secret key for getstream activity stream [api](https://getstream.io/) .  <br/>
SENDGRID_API_KEY : An api key used for e-mail verification [api](https://sendgrid.com/) .  <br/>
<br/>

- Then run the server using: <br/>

```bash
python manage.py runserver
```

## Frontend <br/>

## Mobile <br/>

### Dependencies
We used Gradle to handle dependencies and build the project. You need Gradle 4.1.0 or higher version to compile project.
    
* Project uses Kotlin version 1.4.10
* Target API is 29 and minimum API is 19.
* To build the project, import project to Android Studio from android/app path in github repository, then build project or run the gradle build command in android/app.

# Project Plan

| Task                                 | Requirement       | Details                                                                                                                                                                                                        | Start Date | Deadline   | Assignee(Frontend) | Assignee(Backend) | Assignee(Android) | Predecessor           |
|--------------------------------------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|--------------------|-------------------|-------------------|-----------------------|
| Registration/Sign in                 | 1.1.1.1.          | Registration                                                                                                                                                                                                   | 03.11.2020 | 10.11.2020 | Barış              | Ali / Adil        | Mahir             |                       |
|                                      | 1.1.1.4.          | Profile pages                                                                                                                                                                                                  |            |            | Mert               | Ahmet Emir        | Yahya             |                       |
|                                      | 1.1.2.1.          | Registration info                                                                                                                                                                                              |            |            | Barış              | Ali / Adil        | Mahir             |                       |
|                                      | 1.1.2.3.          | Sign in info                                                                                                                                                                                                   |            |            | Barış              | Ali / Adil        | Ramazan           |                       |
|                                      | 1.1.2.5           | Password reset                                                                                                                                                                                                 |            |            | -                  | Ali / Adil        | Mahir             |                       |
| Profile Page                         | 1.1.5.1.1         | Profile info                                                                                                                                                                                                   | 03.11.2020 | 10.11.2020 | Barış              | Ahmet Emir        | Yahya             |                       |
|                                      | 1.1.5.1.2         |                                                                                                                                                                                                                |            |            | Emirhan            | Ahmet Emir        | Yahya             |                       |
|                                      | 1.1.5.1.3         |                                                                                                                                                                                                                |            |            | Barış              | Ahmet Emir        | Yahya             |                       |
|                                      | 1.1.5.1.4         |                                                                                                                                                                                                                |            |            | Barış              | Ahmet Emir        | Yahya             |                       |
|                                      | 1.1.5.6           | Hidden info                                                                                                                                                                                                    |            |            | Barış              | Ahmet Emir        | Yahya             |                       |
| Project Creation                     | 1.1.3.1.          | Posting a project                                                                                                                                                                                              | 10.11.2020 | 17.11.2020 | Barış              | Buse / Ahmet Emir | Yusuf             |                       |
|                                      | 1.1.3.2.          | Seeking for collaborators state                                                                                                                                                                                |            |            | Barış              | Buse / Ahmet Emir | Yusuf             |                       |
|                                      | 1.1.3.3.          | Post project requirements                                                                                                                                                                                      |            |            | Barış              | Buse / Ahmet Emir | Yusuf             |                       |
|                                      | 1.1.3.4.          | Set project public/private                                                                                                                                                                                     |            |            | Barış              | Buse / Ahmet Emir | Yusuf             |                       |
|                                      | 1.1.4.1.          | Posting files                                                                                                                                                                                                  |            |            | Mert               | Adil              | Yusuf             |                       |
|                                      | 1.1.4.3.          | Add milestone                                                                                                                                                                                                  |            |            | Barış              | Buse / Ahmet Emir | Yusuf             |                       |
|                                      | 1.1.4.4.          | Change state of post                                                                                                                                                                                           |            |            | Mert               | Buse / Ahmet Emir | Yusuf             |                       |
|                                      | 1.1.4.5.          | Link event to project                                                                                                                                                                                          |            |            | Mert               | Ali               | Mahir             |                       |
| Project Page                         | 1.1.8.1           | Setting project details                                                                                                                                                                                        | 10.11.2020 | 17.11.2020 | Mert               | Buse / Ahmet Emir | Mahir             |                       |
| Event Creation                       | 1.1.4.2.          | Adding an event                                                                                                                                                                                                | 17.11.2020 | 24.11.2020 | Barış              | Ali               | Mahir             |                       |
| Milestone 1                          | -                 | Prepare for milestone 1                                                                                                                                                                                        | 17.11.2020 | 24.11.2020 | All team           | All team          | All team          |                       |
| Report                               | -                 | Prepare milestone report                                                                                                                                                                                       | 24.11.2020 | 29.11.2020 | All team           | All team          | All team          |                       |
| Project Page                         | 1.1.8.1           | Tag improvements                                                                                                                                                                                               | 01.12.2020 | 08.12.2020 | Barış              | Ali               | Yusuf             | Earlier 1.1.8.1       |
| Event Creation                       | 1.1.4.2.          | Event improvements                                                                                                                                                                                             | 01.12.2020 | 08.12.2020 | Yunus              | Ali               | Mahir             | Earlier 1.1.4.2.      |
| Editing Project                      | 1.1.4.3.          | Milestone improvements                                                                                                                                                                                         | 01.12.2020 | 08.12.2020 | Yunus              | Ali               | Ramazan           | Earlier 1.1.4.3.      |
|                                      | 1.1.4.4.          | Change state of post                                                                                                                                                                                           |            |            | Yunus              | Ahmet Emir        | Yusuf             | Earlier 1.1.4.4.      |
|                                      | 1.1.4.5.          | Link event to project                                                                                                                                                                                          |            |            | Yunus              | Ali               | Yusuf             | Earlier 1.1.4.5.      |
| Profile System                       | 1.1.5.4           | Set profile public/private                                                                                                                                                                                     | 01.12.2020 | 08.12.2020 | Barış              | Ahmet Emir        | Yahya             |                       |
|                                      | 1.1.5.6           | Hide hidden fields from profile                                                                                                                                                                                |            |            | Barış              | Ahmet Emir        | Yahya             | Earlier 1.1.5.6.      |
| Project Structure                    | 1.2.5.1           | Add new stages                                                                                                                                                                                                 | 01.12.2020 | 08.12.2020 | Mert               | Buse              | Yusuf             | 1.1.4.4.              |
|                                      | 1.2.5.2           | Add new stages                                                                                                                                                                                                 |            |            | Mert               | Buse              | Yusuf             | 1.1.4.4.              |
|                                      | 1.2.5.4           | Add file to project                                                                                                                                                                                            |            |            | -                  | Adil              | -                 | 1.1.4.1               |
| Project Page                         | 1.1.8.2           | View the project's public information                                                                                                                                                                          | 01.12.2020 | 08.12.2020 | Barış              | Adil              | Ramazan           | Earlier 1.1.8.1       |
| Profile Page (Functional)            | 1.2.4.1           | Private profile pages displayed to followers                                                                                                                                                                   | 01.12.2020 | 08.12.2020 | -                  | Adil              | -                 | 1.1.5                 |
| Project Gathering (BACKEND)          | 1.1.3.5           | Sending collaboration request                                                                                                                                                                                  | 01.12.2020 | 08.12.2020 | -                  | Buse / Furkan     | -                 | 1.1.3 - 1.1.5 - 1.1.6 |
|                                      | 1.1.3.7           | Members suggesting new users to project                                                                                                                                                                        | 01.12.2020 | 08.12.2020 | -                  | Buse / Furkan     | -                 | 1.1.3 - 1.1.5 - 1.1.6 |
| Project Page (BACKEND)               | 1.2.6.2           | System shall ensure that project's private information isn't shown to those who are not collaborators.                                                                                                         | 01.12.2020 | 15.12.2020 | -                  | Adil              | -                 |                       |
|                                      | 1.2.6.3           | System shall ensure that guest users can not collaborate or request collaboration.                                                                                                                             |            |            | -                  | Adil              | -                 |                       |
|                                      | 1.2.6.4           | System shall provide necessary mechanism for users to link their profiles with the project.                                                                                                                    |            |            | -                  | Adil              | -                 |                       |
| Project Structure (BACKEND)          | 1.2.5.5           | System shall make private projects to be visible by only the collaborators.                                                                                                                                    |            |            | -                  | Adil              | -                 |                       |
| Follow (BACKEND)                     | 1.1.7.1           | Follow other users with public profile pages                                                                                                                                                                   | 01.12.2020 | 15.12.2020 | -                  | Ahmet Emir        | -                 | 1.1.5                 |
|                                      | 1.1.7.2           | Send follow requests for private profile pages                                                                                                                                                                 |            |            | -                  | Ahmet Emir        | -                 | 1.1.5                 |
|                                      | 1.1.7.3           | Accept/decline following requests                                                                                                                                                                              |            |            | -                  | Ahmet Emir        | -                 | 1.1.5                 |
|                                      | 1.1.7.5           | Unfollow                                                                                                                                                                                                       |            |            | -                  | Ahmet Emir        | -                 | 1.1.5                 |
| Project Gathering (BACKEND)          | 1.1.3.6           | Owners sending invitation to users                                                                                                                                                                             | 08.12.2020 | 15.12.2020 | Mert               | Buse              | Mahir             | 1.1.3 - 1.1.5 - 1.1.6 |
| Search (BACKEND)                     | 1.1.6.1           | Search events, projects and other users                                                                                                                                                                        | 08.12.2020 | 15.12.2020 | -                  | Ali & Ahmet Emir  | -                 |                       |
|                                      | 1.1.6.2           | Customize the search with filters                                                                                                                                                                              |            |            | -                  | Ali & Ahmet Emir  | -                 |                       |
|                                      | 1.1.6.3.1         | Sort user-related search results with these criteria: alphabet order, connection with common teammates, rating                                                                                                 |            |            | -                  | Ali & Ahmet Emir  | -                 | 1.1.5                 |
|                                      | 1.1.6.3.2         | Sort project-related search results with these criteria: alphabet order, relation with users' interest                                                                                                         |            |            | -                  | Ali & Ahmet Emir  | -                 | 1.1.3                 |
|                                      | 1.1.6.3.3         | Sort event-related search results with these criteria: alphabet order, date, submission deadline                                                                                                               |            |            | -                  | Ali & Ahmet Emir  | -                 | 1.1.4.2.              |
| Profile pictures (BACKEND)           |                   | Endpoint for adding profile pictures                                                                                                                                                                           | 08.12.2020 | 15.12.2020 | -                  | Adil              | -                 |                       |
| Notifications (BACKEND)              | 1.2.3.1.1         | Notify users in case of follows, follow requests and ratings on their profiles                                                                                                                                 | 08.12.2020 | 22.12.2020 | -                  | Furkan            | -                 |                       |
|                                      | 1.2.3.1.2         | Notify users in case of project collaboration requests and updates on milestones, files and polls about collaborated projects.                                                                                 |            |            | -                  | Furkan            | -                 |                       |
|                                      | 1.2.3.1.3         | Notify users in case of stage changes about followed and collaborated projects.                                                                                                                                |            |            | -                  | Furkan            | -                 |                       |
| Project Gathering (Frontend-Android) | 1.1.3.5           | Sending collaboration request                                                                                                                                                                                  | 08.12.2020 | 22.12.2020 | Mert               | -                 | Mahir             | 1.1.3 - 1.1.5 - 1.1.6 |
|                                      | 1.1.3.7           | Members suggesting new users to project                                                                                                                                                                        | 08.12.2020 | 22.12.2020 | Mert               | -                 | Mahir             | 1.1.3 - 1.1.5 - 1.1.6 |
| Follow (Frontend-Android)            | 1.1.7.1           | Follow other users with public profile pages                                                                                                                                                                   | 08.12.2020 | 29.12.2020 | Yunus              | -                 | Yahya             | 1.1.5                 |
|                                      | 1.1.7.2           | Send follow requests for private profile pages                                                                                                                                                                 |            |            | Yunus              | -                 | Yahya             | 1.1.5                 |
|                                      | 1.1.7.3           | Accept/decline following requests                                                                                                                                                                              |            |            | Yunus              | -                 | Yahya             | 1.1.5                 |
|                                      | 1.1.7.5           | Unfollow                                                                                                                                                                                                       |            |            | Yunus              | -                 | Yahya             | 1.1.5                 |
| Profile System (BACKEND)             | 1.1.5.2 - 1.2.4.2 | Linking Google Scholar or ResearchGate accounts.                                                                                                                                                               | 15.12.2020 | 22.12.2020 | -                  | Buse              | -                 |                       |
|                                      | 1.1.5.3           | Add ratings and comments to teammates                                                                                                                                                                          |            |            | -                  | Adil              | -                 | 1.1.3                 |
| Search Engine (BACKEND)              | 1.2.1.1.1         | Basic search shall support searching with name and tag.                                                                                                                                                        | 15.12.2020 | 22.12.2020 | -                  | Ali & Ahmet Emir  | -                 |                       |
|                                      | 1.2.1.1.2         | Advanced search shall support searching with the institution, rating, and skills for the user; project stage, due date and linked event for projects; date, submission deadline, location and type for events. |            |            | -                  | Ali & Ahmet Emir  | -                 |                       |
|                                      | 1.2.1.2.1         | Search results shall include the public and followed profiles.                                                                                                                                                 |            |            | -                  | Ali & Ahmet Emir  | -                 |                       |
|                                      | 1.2.1.2.2         | Search results shall include public projects.                                                                                                                                                                  |            |            | -                  | Ali & Ahmet Emir  | -                 |                       |
|                                      | 1.2.1.3           | Search engine shall support semantic search. Semantically related content about the search keywords shall be included in search results.                                                                       |            |            | -                  | Ali & Ahmet Emir  | -                 |                       |
| Search (Frontend-Android)            | 1.1.6.1           | Search events, projects and other users                                                                                                                                                                        | 15.12.2020 | 29.12.2020 | Mert               | -                 | Ramazan           |                       |
|                                      | 1.1.6.2           | Customize the search with filters                                                                                                                                                                              |            |            | Mert               | -                 | Ramazan           |                       |
|                                      | 1.1.6.3.1         | Sort user-related search results with these criteria: alphabet order, connection with common teammates, rating                                                                                                 |            |            | Barış              | -                 | Ramazan           | 1.1.5                 |
|                                      | 1.1.6.3.2         | Sort project-related search results with these criteria: alphabet order, relation with users' interest                                                                                                         |            |            | Mert               | -                 | Ramazan           | 1.1.3                 |
|                                      | 1.1.6.3.3         | Sort event-related search results with these criteria: alphabet order, date, submission deadline                                                                                                               |            |            | Mert               | -                 | Ramazan           | 1.1.4.2.              |
| Project Gathering (Frontend-Android) | 1.1.3.6           | Owners sending invitation to users                                                                                                                                                                             | 15.12.2020 | 29.12.2020 | Mert               | -                 | Mahir             | 1.1.3 - 1.1.5 - 1.1.6 |
| Follow (BACKEND)                     | 1.1.7             | Changes in follow                                                                                                                                                                                              | 22.12.2020 | 29.12.2020 | -                  | Yahya             | -                 |                       |
| Profile System (Frontend-Android)    | 1.1.5.3           | Add ratings and comments to teammates                                                                                                                                                                          | 22.12.2020 | 29.12.2020 |                    | -                 | Yahya             | 1.1.3                 |
| Registration/Sign in (BACKEND)       | 1.1.2.6           | Verification email                                                                                                                                                                                             | 22.12.2020 | 29.12.2020 | -                  | Ali               | -                 | 1.1.1                 |
| Milestone 2                          | -                 | Prepare for milestone 2                                                                                                                                                                                        | 22.12.2020 | 29.12.2020 | All                | All               | All               |                       |
| Report                               | -                 | Prepare milestone report                                                                                                                                                                                       | 29.12.2020 | 05.01.2021 | All                | All               | All               |                       |
| Profile System (Frontend-Android)    | 1.1.5.2 - 1.2.4.2 | Linking Google Scholar or ResearchGate accounts.                                                                                                                                                               | 05.01.2021 | 12.01.2021 |                    | -                 | Yahya             |                       |
| Notifications (Frontend-Android)     | 1.2.3.1.1         | Notify users in case of follows, follow requests and ratings on their profiles                                                                                                                                 | 08.12.2020 | 22.12.2020 | Ahmet Emir         | -                 | Ramazan           |                       |
|                                      | 1.2.3.1.2         | Notify users in case of project collaboration requests and updates on milestones, files and polls about collaborated projects.                                                                                 |            |            | Ahmet Emir         | -                 | Mahir             |                       |
|                                      | 1.2.3.1.3         | Notify users in case of stage changes about followed and collaborated projects.                                                                                                                                |            |            | Ahmet Emir         | -                 | Mahir             |                       |
| Profile System                       | 1.1.5.5           | Report other user profiles for these reasons: Disturbing other users, Sharing unrelated or disturbing posts, Spam, Fake Profile, Stolen Account .                                                              | 05.01.2021 | 12.01.2021 | Barış              | Furkan            | Yahya             |                       |
| Recommendation                       | 1.2.2.1.1         | Recommendation system shall be based on users' previous projects, interest areas, ratings, and skills.                                                                                                         | 05.01.2021 | 12.01.2021 | Yunus              | Ali / Buse        | Yusuf             | 1.1.3                 |
|                                      | 1.2.2.1.2         | System shall recommend possible collaborators to project creators.                                                                                                                                             |            |            | Yunus              | Ali / Buse        | Yusuf             | 1.1.3                 |
|                                      | 1.2.2.1.3         | System shall provide possible project recommendations to users.                                                                                                                                                |            |            | Yunus              | Ali / Buse        | Yusuf             | 1.1.3                 |
| Project Structure                    | 1.2.5.3           | Text editor to edit project files                                                                                                                                                                              | 05.01.2021 | 12.01.2021 | Barış / Mert       | Adil              | -                 | 1.1.4.1               |
| Follow                               | 1.1.7.4           | Activity page about followed users and collaborators                                                                                                                                                           | 05.01.2021 | 12.01.2021 | Barış              | Adil              | Mahir             | 1.1.7                 |
| Registration/Sign in                 | 1.1.2.4           | Terms of Service and Privacy Policy                                                                                                                                                                            | 05.01.2021 | 12.01.2021 | Emirhan            | Buse              | Yusuf             |                       |
| Registration and Sign In             | 1.1.2.2           | Users should be able to sign up with their Google accounts.                                                                                                                                                    | 12.01.2021 | 19.01.2021 | Yunus              | Adil              | Yahya             |                       |
| Guest User                           | 1.1.1.2           | Guests search                                                                                                                                                                                                  | 19.12.2020 | 26.12.2020 | Barış / Yunus      | Ali               | -                 |                       |
|                                      | 1.1.1.3           | Guests home page                                                                                                                                                                                               |            |            | Barış / Yunus      | Ali               | -                 |                       |
| Project Structure (Frontend-Android) | 1.2.5.4           | Add file to project                                                                                                                                                                                            | 19.01.2021 | 26.01.2021 | Emir               | -                 | Ramazan           |                       |
| Milestone 3 Presentation                         | -                 | Prepare for milestone 3                                                                                                                                                                                        | 19.01.2021 | 26.01.2021 | All                | All               | All               |                       |
| Final Deliverable                         | -                 | Prepare for milestone 3                                                                                                                                                                                        | 26.01.2021 | 31.01.2021 | All                | All               | All               |                       |



# Assessment of the customer presentation
Our final presentation consisted of 2 scenarios, 1 for web and 1 for our mobile product. We think that the stories told in during both presentations were compelling, and relatable. But the presentations were not without shortcomings. 
During our presentations we struggled because our server was running on Azure free tier, and this caused quite a bit of a waiting problem during the presentations. Apart from those, there were some things that needed changing, especially in the web part, as mentioned by our no 1 customer, Suzan Üsküdarlı.
Apart from product related issues, we also had a problem as mentioned by our assistants. Perhaps Ahmet Emir was ill prepared or maybe just got excited, we do not know, but there were some problems. However we still think that the presentations covered our product and let our customers rest assured that our final delivery is going to be a success.  

# The code structure and group process
To summarize the way we worked, we have three different teams namely Backend, Android and Frontend all of which are working separately having their preferences on how to implement their part of the project. Group process might differ from team to team. Developers have their own branches for implementing, improving or debugging a feature. We do not have strict rules on how to use branches if no one violates another developer’s branch or the main branch. Every branch is created with a prefix which tags the team it belongs to. After completing their coding developers need to create a pull request. Pull requests can have tags representing how critical they are, what they change, which team they belong to, their status and their type all of which helps reviewers. Every pull request is tested by various continuous integration tools such as Github Actions and Docker. If every test is passed, the code should be reviewed by other developers before being merged to the main branch. Number of reviewers depends on the size and priority of the pull request. After passing, tests and getting confirmed by reviewers, the newly requested code can be merged into the main branch. Backend team follows pep-8 coding standards for a more structured, readable and understandable code. They use a tool called flake8 to test and ensure our code is up to those standards. Poetry and pytest are the other tools they use. Frontend team uses Eslint for a cleaner code. They make sure every pull request has explanatory comments so that reviewers have an easier time to review. They used material-ui themes and components for minimizing disorders in CSS code. Android team uses MVP (model-view-presenter) pattern to organize the presentation layer in the application. They require at least a reviewer for a pull request like the other teams.



# Appendix