\* - is yet to be confirmed with the client

# Administrative enivornment(web-site)

## Users in administrative environment

### Master administrator's (Super User) rights:
- Managing the accounts of library employees (add, edit, remove)
- Same rights as master user's

### Regular administrator's (Master user) rights:
- School management (add, edit, remove)
- Mandatory reading list management (add, edit, remove books)
- Keywords, labels for books(add, edit, remove)
- Android application accounts's management (edit, remove)

## Data held in the system

### Master and regular administrator's information
- E-mail(used for logging in)
- Password(used for logging in, only hash is kept)
- User's real name(to identify account's user)
- Account's type (regular or master administrator)

### School(whose reading list the system contains) information
- School name
- Contact information (eq address, email, mobile nr)
- List of classes
- Mandatory reading lists for each grade

### Book labels/keywords
- Name of the label (probably will use standard keywords from the database)

## Functionality of administrative environment
[For additional explenations click here](https://github.com/taneltomson/tartu-library-app/wiki/Use-Cases)

### Administrative accounts management (only allowed for Super User) [(1)](https://github.com/taneltomson/tartu-library-app/wiki/Use-cases:-Administrative-accounts-management)
*   Can see list of administrative users with their name, e-mail (@mailto link) \* time when last logged in \* (1.1)
*    Add new administrative user account: input e-mail address, receive link where user can set password, input real name and create valid account. (1.2)
*     Remove administrative user account. (1.3)
*    Edit administrative user account(e-mail, name). (1.4)
*    Change account's type (master or regular administrator) (1.5)
*   At least one super user account has to be always present - cannot be removed nor changed to master user account. (1.6)

### Mandatory reading list management (school  and grade view) [(2)](https://github.com/taneltomson/tartu-library-app/wiki/Use-cases:-Mandatory-reading-list-management)
*  List of schools (name, classes, \* contact information, number of mandatory books \*) (2.1)
*  Add school to the list (name of school, add classes, \*contact information\*). (2.2)
*  Change school's information (see previous requirement) (2.3)
*  Remove school from system (2.4)
*   List of classes (2.5)
*  Add classes to school (2.6)
*  Remove classes from school (2.7)


### Mandatory reading list management (book view) [(3)](https://github.com/taneltomson/tartu-library-app/wiki/Use-cases:-Mandatory-reading-list-management)
*   Mandatory reading list for each class (3.1)
*   Add book(s) to each grade's reading list (3.2)
*   Remove book(s) from each grade's reading list (3.3)  
*   \*Copy reading list from one grade to another?\* (3.4)
*   \*Add several books to compulsory reading list at once\* (3.5)

### Book labels/keywords management [(4)](https://github.com/taneltomson/tartu-library-app/wiki/Use-cases:-Mandatory-reading-list-management)
*  List of books (book information, assigned labels) (4.1)
*  Add label(s) (4.2)
*  Remove label(s) (4.3)
*  Search books via different parameters (\*title, year, author, label\*) (4.4)
*  Autocomplete in search (automatic recommendations when searching) (4.5)
*  \*Add one or several labels at once for multiple books - for all that search finds. (e.q. label 'it-education' for all Bob Martin's books)\* (4.6)

### TODO:
- **To generate reading recommendations based on gender and age we need reading preferences from lots of readers (difficult, unlikely) or it is needed to add books manually for each target group (e.q. 12-14, Harry Potter). Could it be done by keywords (less work for library employees)? Age based book recommenndations should be a point of discussion **

# Android application

**See mockups [here!] (https://github.com/taneltomson/tartu-library-app/wiki/Mockups-for-Android-application)**
## Start application
- If previously used, last used preferences will be used (school, search filters, etc)

## See your own mandatory reading list (Mockups A2, A3, A4 and A6)
- Choose school (and grade). Selection will be saved locally into user's mobile
- If previously searched, load automatically samel school's \*(grade)\* list
- Display mandatory reading list, links for books additional information page

## Reading recommendations (Mockup B10)
- Find similar books (based on labels, author, genre, etc)
- Search books via labels
- Search books via age groups  (\*pre-school, primary, basic, secondary schol- list in coordination\*). Search is based on age-specifc labels

## See book's additional information (for both, books in compulsory reading list and recommended books as well)
- \*Displays existing information, exact information to be portrayed will become clear when we can see the data.\*

## General functional requirements
- Back button works on every page (user does not have to repeat inquiries)
- \*Application could save mandatory reading list accompanied by detailed book's information alongside with reading recommendations into users mobile phone so they would be accessible without internet connection.\*
- \*Support different android versions: 4.0 and higher\*
- \*Error messages when application is used without internet connection\*
- \*Do we have a Google Play account where to upload this application?\*

### TODO:
- Google Play account, where to upload application?

### TODO (IDEAS):
- If we could get book titles also in English, we would would have much more data to use