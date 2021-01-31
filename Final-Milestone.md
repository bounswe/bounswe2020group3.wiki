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
| Mahir Efe KAYA      | [Android] Implemented recommended projects view <br/> [Android] Implemented recommended users feature in invite view. <br/> [Android] Fixed the bug from doing many things onCreateView |
| Ramazan Koç     | [Android] Implemented google scholar linking and publications <br/> [Android] Implemented search filter <br/> [Android] Implemented view milestones in project details <br/> [Android] Fixed bugs in Android project|
| Ahmet Emir Kocağa | [Frontend] Implemented notifications. <br/> [Frontend] Implemented recommendations.<br/>[Frontend] Fixed bugs.<br/>[Frontend] Helped other team members with their tasks and gave feedback to team members.<br/>[Frontend] Made design changes in the frontend.<br/>[General] Made the final milestone presentation of the frontend.<br/>[General] Wrote the project assessment part of the final milestone report.<br/>[General] Played an active role in group communication.|
| Yahya Bedirhan Pak      | [Android] Implemented user report system <br/> [Android] Fixed profile picture bug on invite page <br/> [Android] Implemented displaying projects that user is member instead of owner <br/> [Android] Implemented invitation accept/reject <br/> [Android] Made UI updates and bug fixes on several points of the application ([#680](https://github.com/bounswe/bounswe2020group3/pull/680)) |
| Furkan Cansever    | Implemented Activity Stream <br/> Fixed bugs with notification model and changed some notification test cases <br/> Reviewed the mail verification system |
| Buse Giledereli   | Fixed problems with Google Scholar linking <br/> Implemented recommendation mechanism for users and projects <br/> Sorted search results with recommendation order |
| Barış Başmak | [Front-End] Implemented the File Upload and Edit Page <br/> [Front-End] Fixed a bug in follow request accept and reject <br/> [Front-End] Implemented Guest User Enabling in the whole project <br/> [Front-End] Implemented pagination for projects in homepage <br/> [Front-End] Implemented profile navigation by clicking on project members <br/> [Front-End] Fixed a bug causing comments to not to be deleted <br/> [Front-End] Fixed a bug causing collaboration invites' initiators' names disappearing <br/> [Front-End] Fixed a visual bug with recommended project section <br/> [Front-End] Changed the Readme and made it clearer <br/> [General] Wrote the customer presentation assessment for the milestone report|
| Ali Furkan Budak |  |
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

# Requirements

# Design Documents

# User Manual

You can visit the [web-manual](https://github.com/bounswe/bounswe2020group3/blob/master/deliverables/User-Manual-Web.pdf) to see the web version of the user manual and [android-manual](https://github.com/bounswe/bounswe2020group3/blob/master/deliverables/PaperLayer_Android_User_Manual.pdf) to see the Android version


# System Manual

## Backend
### How to build and run on local
Clone repository <br/>
Open terminal and change folder to ..\bounswe2020group3\backend <br/>
Execute following command on terminal to install dependencies: <br/>
```bash
poetry install
```
Execute following command on terminal to open poetry shell: <br/>

```bash
poetry shell
```
Install PostgreSql in your computer and set up our database instance using (link). <br/>

Execute following commands to migrate databse: <br/>
```bash
python manage.py makemigrations
python manage.py migrate
```

### Configuration
Paperlayer needs  some information stored in environment variables for some opreations.   <br/>
Create following environment variables for database: <br/>

‘DJANGO_ENV’ <br/>
'NAME' <br/>
'USER' <br/>
'PASSWORD' <br/>
'HOST' <br/>
'PORT’ <br/>

Following environment variables are necessary for some features but not mandatory for server to run: <br/>
EMAIL_HOST_PASSWORD : Password of e-mail account that Paperlayer uses. <br/>
AWS_ACCESS_KEY_ID : Access key id to Amazon AWS S3 bucket that stores files uploaded by users. <br/>
AWS_SECRET_ACCESS_KEY : Secret key of Amazon AWS S3 bucket that stores files uploaded by users. <br/>
STREAM_API_KEY :  Api key for getstream activity stream api. <br/>
STREAM_API_SECRET : Secret key for getstream activity stream api <br/>
<br/>

Then run the server using: 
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
| Guest User                           | 1.1.1.2           | Guests search                                                                                                                                                                                                  | 15.12.2020 | 22.12.2020 | Barış / Yunus      | Ali               | -                 |                       |
|                                      | 1.1.1.3           | Guests home page                                                                                                                                                                                               |            |            | Barış / Yunus      | Ali               | -                 |                       |
| Project Structure (Frontend-Android) | 1.2.5.4           | Add file to project                                                                                                                                                                                            | 19.01.2021 | 26.01.2021 | Emir               | -                 | Ramazan           |                       |
| Milestone 3 Presentation                         | -                 | Prepare for milestone 3                                                                                                                                                                                        | 19.01.2021 | 26.01.2021 | All                | All               | All               |                       |
| Final Deliverable                         | -                 | Prepare for milestone 3                                                                                                                                                                                        | 31.01.2021 | 26.01.2021 | All                | All               | All               |                       |



# Assessment of the customer presentation
Our final presentation consisted of 2 scenarios, 1 for web and 1 for our mobile product. We think that the stories told in during both presentations were compelling, and relatable. But the presentations were not without shortcomings. 
During our presentations we struggled because our server was running on Azure free tier, and this caused quite a bit of a waiting problem during the presentations. Apart from those, there were some things that needed changing, especially in the web part, as mentioned by our no 1 customer, Suzan Üsküdarlı.
Apart from product related issues, we also had a problem as mentioned by our assistants. Perhaps Ahmet Emir was ill prepared or maybe just got excited, we do not know, but there were some problems. However we still think that the presentations covered our product and let our customers rest assured that our final delivery is going to be a success.  

# The code structure and group process
To summarize the way we worked, we have three different teams namely Backend, Android and Frontend all of which are working separately having their preferences on how to implement their part of the project. Group process might differ from team to team. Developers have their own branches for implementing, improving or debugging a feature. We do not have strict rules on how to use branches if no one violates another developer’s branch or the main branch. Every branch is created with a prefix which tags the team it belongs to. After completing their coding developers need to create a pull request. Pull requests can have tags representing how critical they are, what they change, which team they belong to, their status and their type all of which helps reviewers. Every pull request is tested by various continuous integration tools such as Github Actions and Docker. If every test is passed, the code should be reviewed by other developers before being merged to the main branch. Number of reviewers depends on the size and priority of the pull request. After passing, tests and getting confirmed by reviewers, the newly requested code can be merged into the main branch. Backend team follows pep-8 coding standards for a more structured, readable and understandable code. They use a tool called flake8 to test and ensure our code is up to those standards. Poetry and pytest are the other tools they use. Frontend team uses Eslint for a cleaner code. They make sure every pull request has explanatory comments so that reviewers have an easier time to review. They used material-ui themes and components for minimizing disorders in CSS code. Android team uses MVP (model-view-presenter) pattern to organize the presentation layer in the application. They require at least a reviewer for a pull request like the other teams.



# Appendix