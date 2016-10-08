* [Functional requirements](https://github.com/taneltomson/tartu-library-app/wiki/Functional-requirements)
* [Non Functional requirements](https://github.com/taneltomson/tartu-library-app/wiki/Non-Functional-requirements)



# **Project vision and functional requirements**

## Project vision
The application will help provide book recommendations and provide easy access to pupil's compulsory reading lists.
The main application will be available to the public and is aimed mostly at younger readers. The administrative module will be used by library employees.
The main application will be Android based, the employees will be able to access the administrative module using a Web interface.

## Functional requirements for Android application
* User can create an account (using Facebook login or email and password)
* User can see compulsory reading lists of specific classes in the chosen school
* User can get reading recommendations based on various selected criteria (such as age, search keywords, previously liked books etc)
* A logged in user can save his chosen criteria (for later usage in the recommendation process)
* User can see information (author, labels, publishing year etc) about the recommended books 

## Functional requirements for user interface for administrative purposes
* Library employee can add new schools to the compulsory reading list
* Library employee can add new books to school's compulsory reading list
* Library employee can edit each school's mandatory reading list
* Library employee can edit information about books (add keywords)
* Library employee can oversee accounts

# **Non-functional requirements**
* At least 90% of users say the application to be intuitive
* The Android application should support Android 4.0 and newer versions
* The Andorid application should support all screen resolutions
* The Android application should act properly to the phone's notifications
* The Android application should support Estonian and English  characters
* The user interface for administrative purposes reacts within 3 seconds

## Initial architectural choices

The Android app will be created using the Android framework, the Web interface will be programmed in PHP using the Codeigniter framework. MySQL will be used as the database system. The specific technology for the implementation of the recommendation algorithm will be determined in the future.

# **Project Plan**
Project Plan was made collaboratively and all the decisions were unanimous.
## Roles in Project
* **Mihkel Vilismäe** - Project leader, Android app, database management
* **Gert Vaikmäe** - Administration web interface
* **Ainika Adamson** - Wiki management, recommendation algorithm design
* **Tanel Tomson** - Recommendation algorithm design

## Communication means
* Team: Skype, Facebook, Github
* Lecturer/mentor: Weekly meetings, Github, e-mail
* Client: E-mail, face-to-face when needed

## Work Process
The customer will be 
explained how the application is going to work and the
algorithm will be developed by taking into account the 
customer's wishes and requirements. We say that task is 
done when it is functioning as expected and we can find no bugs. 
The team has divided the work into parts and assigned each part
to one or more team members, however before customer review
every team member has to satified with the outcome. 

## Scope
**Tasks for October**

* Recommendations algorithm developed  
* User interface for mandatory reading list
* First prototype for Android application
* Establishing a connection to the existing library database and retrieving data from it

**Tasks for November**
* Recommendations algorithm perfected
* Android application development ready
* Library workers can add/edit mandatory reading list and add book for recommendation list
* Possibility for user to log in, save and mark preferable books

**Tasks for December**
* Final debugging
* Time to fix unexpected shortcomings

# **Collaboration Infrastructure - VCS, Wiki and Issue Tracker**
Github will be used for all three requirements, documentation is managed by Ainika