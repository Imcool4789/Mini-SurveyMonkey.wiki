## Milestone 1 - March 11, 2022
- [x] CircleCI and Heroku Integration
- [x] Database Integration (H2)
- [x] Kanban Board Setup with 'backlog', 'in progress', 'completed' columns
- [x] GitHub Issues for Weekly Scrum
- [x] Code Reviews on pull requests to master prior to commit
- [x] Spring Boot Application code functional and deployable via jar on Heroku
- [x] Model Setup Done (Survey, Question, Answer, User)
- [x] Tests for Controllers, Application, Database and Models
- [x] Diagrams (UML Class and ER)
- [x] Handles 2 form submissions (logging in and survey question creation) with valid mappings and views as outputs 
- [x] Ability to login as either surveyor or user  
- [x] Ability to logout when logged in as either surveyor or user
- [x] Ability to navigate through app with respective permissions. User can only view survey, Surveyor can view and create survey questions
- [x] Ability to add all 3 types of questions to a survey with a name 
- [x] Ability to add questions to a survey and view the updated list of questions in the survey
- [x] Ability to view most relevant redirects as viewable html pages with data presented visually instead of passing around JSON and display JSON objects  

## Plans for Milestone 2 - March 25, 2022
- [ ] Refactor Answer Model into different types (MCAnswer - John, NumberRangeAnswer - Vis, OpenAnswer - Kashish)
- [ ] Implement capability to add answers into survey questions - John
- [ ] Intgerate MongoDB - John
- [ ] Storing user and accessing user info via DB - Vis
- [ ] Storing questions and access via DB - Kashish
- [ ] Storing answers and access via DB - John
- [ ] Create DB tests - John
- [ ] Create Results page - Vis
- [ ] Creating multiple questions within same page - Vis
- [ ] Update Diagrams with progress 
- [ ] Create remove question functionality - Kashish
- [ ] Navigating through survey in user POV - John
- [ ] Implement Tests for Answer creation within survey - John
- [ ] Adding and Removing Questions from survey tests - Kashish
- [ ] Implement Answer Model tests (MCAnswer - John, NumberRangeAnswer - Vis, OpenAnswer - Kashish)
- [ ] Ability to close survey and return results - Kashish
- [ ] Update README
- [ ] Update Kanban board - Everyone
- [ ] Create weekly issues for scrums - Everyone

## Diagrams

### DB Diagram
![image](https://github.com/Imcool4789/Mini-SurveyMonkey/blob/master/diagrams/Group5_DB_Diagram_John_Warde.png)

### UML Class Diagram
![image](https://github.com/Imcool4789/Mini-SurveyMonkey/blob/772e571fc2db0acbb9a34085022316b1f59b24e5/diagrams/Group5_Class_UML_Vis_Kirubakaran.png)