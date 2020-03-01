## Table Of Context

* [Functional Requirements](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#functional-requirements)
  * [Register/Login/Logout](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#registerloginlogout)
  * [Community](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#community)
  * [Data Types](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#data-types)
  * [Posts](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#posts)
  * [Semantic Tags](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#semantic-tags)
  * [Comments](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#comments)
  * [Inappropriate Post Flagging](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#inappropriate-post-flagging-issue-8)
  * [Subscription](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#subscription)
  * [Notification](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#notification)
  * [Semantic Search](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#semantic-search)
  * [Add Information to Posts](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#add-information-to-posts)
  * [Admin Page](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#admin-page)
* [Nonfunctional Requirements](https://github.com/batidibek/SWE_574_Group_2/wiki/Requirements#nonfunctional-requirements)


### Functional Requirements 

#### Register/Login/Logout 

**RLL1.** Users shall be registered to the system, to login to the system. 

**RLL2.** Users shall be connected to the Internet. 

**RLL3.** At registration, the system asks the user for the email, username, and password. It will check if the username has been taken and will close if the username is not taken and will go back to the main login menu.  

**RLL4.** The system shall warn the user in case of a wrong username or password. 

**RLL5.** The system shall warn the user if no user for the given username has been found. 

**RLL6.** The system shall warn the user if the given username has already taken. 

**RLL7.** The system shall warn the user if the password does not match with the given username. 

**RLL8.** To be able to Logout the user shall be already logged into the system. 

**RLL9.** The logout function will close the application. 

#### Community

**CMN1.** Each community shall have a geolocation information.

**CMN2.** Each community shall have semantic tag(s).

**CMN3.** Each community shall have a title and description.

**CMN4.** User shall be able to view communities on map based on their geolocations and navigate to them.

#### Data Types

**DT1.** Each community shall have a primitive data type.

**DT2.** Users shall edit data types.

**DT3.** Users shall add new data types to community.

**DT4.** User shall be able to define the community specific data types of posts.

**DT5.** Complaint data type shall have a status option to define the post as fixed, open or in progress.

#### Posts

**P1.** Each posts of a community shall inherit name, description and semantic tag from data types.

**P2.** A user shall create a post for a community if and only if the user joined that community.

**P3.** Community builders shall edit the community post.

**P4.** Users shall be able to write comments on posts.

**P5.** Users shall be able to report inappropriate posts.

**P6.** Each post shall have a complaint post type to provide users with creating complaints under that community.

#### Semantic Tags

**ST1.** Communities shall be found by help of semantic tags.

**ST2.** Each community shall have a name, description and related semantic tags.

**ST3.** Each posts of a community shall inherit name, description and semantic tag from data types.

**ST4.** Community owners shall decide their own user-specific semantic tags.

**ST5.** Users shall navigate to related wiki pages of communities semantic tags.

#### Comments

**C1.** Users shall be able to write comments on posts.

**C2.** Users shall be able to view who wrote comments with name and picture.

**C3.** System shall be able to detect inappropriate comments.

**C4.** User shall be able to add comment to a post as a video or audio.

**C5.** User should join the community before commenting a post in it.

#### Inappropriate Post Flagging [Issue #8](https://github.com/batidibek/SWE_574_Group_2/issues/8)

**PF1.** Users shall be able to flag a post for being inappropriate.

**PF2.** Users shall be able to specify a reason for flagging a post.

**PF3.** A post shall be reviewed by moderators or removed automatically if a certain number of users flag it.

#### Subscription

**S1.** Users shall be able to subscribe to many communities to receive updates about them.

**S2.** The number of subscribers shall be tracked and displayed for communities.

**S3.** Users shall receive community recommendations based on the communities subscribed to.

**S4.** Users shall be able to follow other community users.

#### Notification

**N1.** Users shall receive notifications about new posts from the communities and users they are subscribed to.

**N2.** Users shall receive notifications about new comments in their posts.

**N3.** Users shall receive notifications whenever they are mentioned in any post across the system.

**N4.** Users shall be able to get notifications whenever they are logged in.

**N5.** Community owners shall be notified when their posts are flagged as an inappropriate post.

#### Semantic Search

**SS1.** Every user shall make semantic search on the posts for a specific data type.  

**SS2.** A user shall make a search filtering through both one field or multiple fields.  

**SS3.** Number fields shall be filtered with “equals”, “not equal”, “greater than” and “less than” conditions.  

**SS4.** Text fields shall be filtered with “equals”, “not equal”, “contains” and “not contain” conditions.  
 
**SS5.** Date fields shall be filtered with “equals”, “not equal”, “older than” and “newer than” conditions.      

#### Add Information to Posts

**AITP1.** Users shall add information for tips, hints, people and organizations annotating any part/field of a post.  
  
**AITP2.** A user shall add information to a post if he/she subscribes the related community.  

**AITP3.** Users shall add information in text, image, video and audio formats.  

**AITP4.** Users also shall be able to flag added information as inappropriate like they do on posts.  

**AITP5.** A user shall be able to fix a complaint post even if that user is not owner of that community.

#### Admin Page

**AP1.** Admin shall be able to view a summary report which includes trends on the system such as most popular communities, most favorite posts and most inappropriate posts.

### Nonfunctional Requirements

**NFR1.** _(Usability)_ The application needs to be user-friendly.

**NFR2.** _(Security)_ Password requirements - length shall be 8 charachter and should be include special characters.

**NFR3.** _(Security)_ Inactivity timeouts - The system shall be logout the user if there is no activity for an hour.

**NFR4.** _(Audit)_ Audited database fields - which data fields require audit info

**NFR5.** _(Audit)_ User's transactional time stamps

**NFR6.** _(Performance)_ Response times – application loading, browser refresh times, etc.

**NFR7.** _(Performance)_ Processing times – functions, calculations, imports, exports

**NFR8.** _(Performance)_ Query and Reporting times – initial loads and subsequent loads, ETL times

**NFR9.** _(Documentation)_ System documentation

**NFR10.** _(Documentation)_ Process of development, meetings, work effort, and the design documents should be documented via GitHub Wiki pages.

