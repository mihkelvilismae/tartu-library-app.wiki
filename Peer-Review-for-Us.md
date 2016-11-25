# Peer review to Tartu City Library App

## Administrator interface

### Code review  
- \tartu-library-app\AdminInterface\application\controllers\View.php  
Contains a huge block of commented code, which is not used anymore.
  
- \tartu-library-app\AdminInterface\application\views\welcome_message.php  
File contains style elements which should probably be in an external stylesheet.
  
- \tartu-library-app\AdminInterface\application\views\errors\html\error_general.php  
File contains style elements which should probably be in an external stylesheet.
  
- \tartu-library-app\AdminInterface\application\views\errors\html\error_db.php  
File contains style elements which should probably be in an external stylesheet.
  
- \tartu-library-app\AdminInterface\application\views\errors\html\error_404.php  
File contains style elements which should probably be in an external stylesheet.
  
- \tartu-library-app\AdminInterface\application\models\Database_model.php  
Very well done. Everything is organized and neat.
  
**[BUG]**  
For each input field it should check if the information being entered is legitimate. For example email should contain the "@" symbol and telephone number only numbers. Right now user can insert pretty much aything.  
  
Unfortunately there were no seperate release notes present in the wiki and the only release notes we found were in the readme file. Those notes seemed to be for the 1st/2nd iteration, so we have no idea which functions are still in development and which functional requirements are assumed to be working properly.  
  
Some files contain codeblocks that are commented out. Before the deadline, make sure that you look through them and delete everything that isn't needed anymore.  

### Installation test  
Took approximately 20 minutes.   
Faced minor problems like ports had been preoccupyed: Skype and MySQL were using the preconfigured ports. (Not the developers problem)  
Everything else worked.  
Code was taken from master branch.  
PS: Did not have access to live version.

### Acceptance test  
#### USE CASES Administrative accounts management
**Was not present in localhost. Maybe present in live version.**
#### USE CASES Mandatory reading list management
#####School view - administrator can add, edit and remove information about schools
Administrator can see list of schools, clicking on the school takes user to grade view. Outcome: see all schools whose reading lists system contains. (2.1) (2.5)  
**Can see a list of schools. Clicking on school does not take to grade view.**  

Administrator can click on 'Add' button. Input sheet appears - user adds school's name, classes, contact information. Outcome: User can add new schools to the system. (2.2)
**Add button works. Added school. School appeared in list and also in database.**  

Administrator can click on 'Edit' button. User should select school and input sheet appears again. Purpose: User can edit information about schools (e.q change their e-mail) (2.3)  
**Edit button works. After edditing, all fields were updated in browser as well as in the database.**

Administrator can click on 'Remove' button. User should select school and press button 'OK' Purpose: user can remove schools from the system. (2.4)  
**Remove button works.  School was removed from view and database.**

#####Grade view - administrator can add and remove grades for each school  
User clicks on 'Add' button, sheet appears, where user can input grade. Outcome: user can add books for each grade in the reading list. (2.6)  
**Adding new grade works.**

Administrator can click on 'Remove' button. User should select grade and press button 'OK'. Outcome: user can delete grades that do not have reading list anymore (2.7)  
**Remove grade works.**

#####Book view - administrator can add, edit and remove information about books (3.1) (4.1)  
User clicks on 'Add' button, sheet appears, where user can input book's information (title, year, label, author). Outcome: user can add books for each grade in the reading list. (3.2)(4.2)  
**Add works. User can’t input information about the book. Books have been predefined. User can select the book to add.**

User clicks on 'Edit' button, sheet appears, where user can input book's information (title, year, label, author).  Outcome: user can update already existing books in the system. (4.2)  
**Edit button allows the removal of a book from the list or transferring the list to another class.**

Administrator can click on 'Remove' button. User should select book and press button 'OK'. Outcome: user can delete books that are not int he reading list anymore (3.3) (4.3)  
**Delete button works.**

Administrator can click on 'Search' button. User should select filters (such as keywords, title, author) and input their parameters. Pressing 'OK' will display results. Outcome: user can search for books via different parameters. (4.4) (4.5)  
**No search is present.**  

####Functionality wise:
#####Users in administrative environment  
**Was not present in localhost. Maybe present in live version.  **
#####Data held in the system
**Master and regular administrator's information  
Tables empty in localhost.**

School(whose reading list the system contains) information
* School name
* Contact information (eq address, email, mobile nr)
* List of classes
* Mandatory reading lists for each grade   
**Are present.**

Book labels/keywords
* Name of the label (probably will use standard keywords from the database)  
**Is present.**

#####Functionality of administrative environment
Administrative accounts management (only allowed for Super User) (1)  
**Was not present in localhost. Maybe present in live version.**

Mandatory reading list management (school and grade view) (2)  
* List of schools (name, classes, * contact information, number of mandatory books *) (2.1)
* Add school to the list (name of school, add classes, *contact information*). (2.2)
* Change school's information (see previous requirement) (2.3)
* Remove school from system (2.4)
* List of classes (2.5)
* Add classes to school (2.6)
* Remove classes from school (2.7)  
**All of these work.**

Mandatory reading list management (book view) (3)
* Mandatory reading list for each class (3.1)
* Add book(s) to each grade's reading list (3.2)
* Remove book(s) from each grade's reading list (3.3)
* Copy reading list from one grade to another?* (3.4)
* Add several books to compulsory reading list at once* (3.5)  
**First three work.**

Book labels/keywords management (4)
* List of books (book information, assigned labels) (4.1)
* Add label(s) (4.2)
* Remove label(s) (4.3)
* Search books via different parameters (*title, year, author, label*) (4.4)
* Autocomplete in search (automatic recommendations when searching) (4.5)
* *Add one or several labels at once for multiple books - for all that search finds. (e.q. label 'it-education' for all Bob Martin's books)* (4.6)  
**Not present in current system.**

###Design issues 
More space for titles on buttons required. EG: ’Raamatunimekirjad’  
Idea: Show the selected view by highlighting/coloring the button that lead to the view.  
The sidebar travels to the top of the table when 'Schools' view is selected.  
Idea: Change the height and width properties.  

###Other suggestions  
Maybe consider having some kind of alert messages if something gets deleted, added or changed. This will let users know if their operation was a success or not. Could be like: "Added a new school to schools". 

## Android application

### Code review  

* Activities/MainActivity.java  
line 39: function startMandatoryReading contains expression true or another function. The else block will never be reached. This might be a part of development.  
Otherwise seems fine. Few comments/documentation.  

* Activities/BooksListActivity.java  
Seems fine. Needs refactioring in the end.  

* Activities/ClassesListActivity.java  
Seems fine.
 
* Activities/RecommendationActivity.java  
lines 410, 412 and 414 have warnings about possible NullPointerExceptions.  
Same file contains more warnings about possible NullPointerExceptions.  
Those can also be false positives.  
Otherwise good.  

* Activities/SchoolsListActivity.java  
Contains the same develop time true or expression.  
Seems good.  

* Fragments/*  
Both files seem ok.  

* Interfaces/*  
Have used interfaces.  


* Items/Item.java  
If id and name fields are public, then there is no point in having getters and setters.  
Also noticed multiple sub-classes without any additions.

* Various/AppManagerSingleton.java  
Unused filed selectedBookListId reported by Android Studio. Might be used in another file.  

* Various/DatabaseLayerImpl.java  
In function getAuthors, interesting choice of variable name. (Code readability)  
Otherwise seems fine.

* Various/DatabaseManagerSinleton.java  
Seems fine  

* Various/JsonTask.java, Various/ListAdapter.java and Various/TextAutocompleteListAdapter.java  
Also seem fine.

* xml files were also used well.  

####Conclusion:
The code is well made. In the final phases, the code could be refactored and documented to improve readability.

### Installation test  
No instructions were given. After a few hours, I was able to deploy the application on my device (LG G4 running android 6 (23)) and test the application.  
The code was taken from Mihkel-test branch.

### Acceptance test based on functional requirements
####Start application
If previously used, last used preferences will be used (school, search filters, etc)  
**Could not confirm.**

####See your own mandatory reading list (Mockups A2, A3, A4 and A6)
* Choose school (and grade). Selection will be saved locally into user's mobile  
**Where will the selection be displayed? Couldn't locate.**
* If previously searched, load automatically samel school's *(grade)* list  
**Could not confirm.**  
* Display mandatory reading list, links for books additional information page  
**List were displayed. Links to additional information were not present.**

####Reading recommendations (Mockup B10)
* Find similar books (based on labels, author, genre, etc)
* Search books via labels
* Search books via age groups (*pre-school, primary, basic, secondary schol- list in coordination*). Search is based on age-specifc labels  
**Search was present, however I was unable to use it. (No use case or test case was given to test the functionality. I lacked the knowledge.)**

####See book's additional information (for both, books in compulsory reading list and recommended books as well)
* *Displays existing information, exact information to be portrayed will become clear when we can see the data.*  
**Couldn't locate.**

####General functional requirements
* Back button works on every page (user does not have to repeat inquiries)  
**Back button works.**
* Application could save mandatory reading list accompanied by detailed book's information alongside with reading recommendations into users mobile phone so they would be accessible without internet connection.*  
**Could not confirm.**
* Support different android versions: 4.0 and higher*  
**Present. However the code was set to Sdk version 24. Luckily got it to work on 23, but some errors regarding Gradle appeared in process and the build and launch on my hardware device required avoiding continuous warnings.**  
* *Error messages when application is used without internet connection*  
**Error message was not displayed.**

##Suggestions  
* Fix documentation.
* Check what has been done and what needs improvement.
* Wiki seemed a bit lacking. Was hoping to find use cases and deploy guide for android application.
