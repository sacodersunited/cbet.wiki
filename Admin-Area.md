:sparkles: **New Features** :sparkles:
Two new features for CBET

### Countdown Timer
- [ ] add countdown timer to navbar
- [ ]  tie enrollment form w/ countdown

### Career Page
- [x] carousel for featured jobs
- [x] hot jobs section 
- [ ] blog w/ industry related material
- [x] event section for job fairs
- [x] externship sign up

Database schema

2 Tables

Table called tbl_Content with Properties:
ID int identity 
Cbet_Title varchar
Content varchar(max) 
Status bit

Table called tbl_CbetContentCategory:

Id int identity
Category varchar

Global Fields
* Title
* Description (htmlArea for blog) varchar max
* Partner Name
* Created By
* Created date
* Modify by
* Modify date
* Status - Active or Disabled
* Category - 3 categories. Jobs, Events, and Blog
* Link
* Thumbnail 
* Author (for Blogs)
* Start Date (for Events)
* End Date (for Events)
* Location (for Events)
* Tags (optional)
* Featured - boolean (for Job Carousel)
