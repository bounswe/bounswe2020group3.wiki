## Meeting Details
```
Date: 10.11.2020
Time: 15:00-17:00
Location: Zoom Channel
```

## Attendees

1. Mahir Efe KAYA
2. Ahmet Emir Kocaağa
3. Ramazan Koç
4. Buse Giledereli
5. Ali Furkan Budak
6. Barış Başmak
7. Furkan Cansever
8. Yusuf Bayam
9. Yahya Bedirhan Pak
10. Adil Numan Çelik
11. Ahmet Mert Tahran
12. Emirhan Yasin Çetin

## Agenda

1. Discussing when to move to the new database.
2. Discussing the annotation requirement.
3. Discussing deployment with Docker.
4. Discussing automatization and branching.
5. Discussing Database fields.
6. Choosing a color scheme for the app.
7. Discussing unit testing.

## Meeting Notes

1. Decided to move after deployment.
2. Customer will further explain the requirement.
3. Using Heroku App was suggested by Furkan Cansever. Could be used as a temporary solution. Later we will look at deploying to an AWS Server.
4. Everyone will merge to the master branch. Continuous integration tests will be done at this phase. After a certain time (like once a week), we will deploy a production branch. Each team must decide which tests should be run before this merge.
5. Database Models could be seen by class diagrams.
6. A dark blue theme was decided.
7. Unit tests should be added for each code submission. Flake8 was suggested.
8. We can Dockerize the database, should be investigated further.

## Actions List

| Item                                   | Responsible                  | Due date    |
|----------------------------------------|------------------------------|-------------|
| Heroku App | Furkan Cansever | 14.11.2020 |
| Create an AWS Account |  Barış | 14.11.2020 |
| Research Docker | All members | 17.11.2020 |
| Project creation will be implemented for Backend  |     Backend Team    | 17.11.2020 |
| Project creation will be implemented for Frontend |    Frontend Team    | 17.11.2020 |
| Project creation will be implemented for Android  |  Android Team   | 17.11.2020 |
| Project page will be implemented for Backend  |  Backend Team   | 17.11.2020 |
| Project page will be implemented for Frontend  |  Frontend Team   | 17.11.2020 |
| Project page will be implemented for Android  |  Android Team   | 17.11.2020 |
| Event creation will be implemented for Backend |     Backend Team    | 17.11.2020 |
| CICD discussion |  Yahya, Barış, Yunus | 17.11.2020 |
| Database dockerization information sharing |  Yahya | 17.11.2020 |
| Add unit tests for previous work |  Backend Team | 17.11.2020 |