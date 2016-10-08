*** IN TRANSLATION, WIP ***

06.10 14:00 Täpsustame nõudeid

\* - on lahtine - tuleb täpsustada, kas on tarvis/mõtet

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

### Management of administrative accounts (only master administrative)
- Can see list of administrators with their name, e-mail (@mailto link) \* time when last logged in \*
- Add new administrative account: input e-mail address, receive link where user can set password, input real name and create valid account. 
- Remove administrative account.
- Edit administrative account(e-mail, name).
- Change account's type (master or regular administrator)
- At least one master administrative account has to be always present - cannot be removed nor changed to regular administrator account.

### Mandatory reading list management
- List of schools (name, classes, \* contact information, number of mandatory books \*)
- Add school to the list (name of school, add classes, \*contact information\*).
- Change school's information (see previous requirement)
- Remove school from system
- List of classes
- Add classes to school
- Remove classes from school 


### Mandatory reading list management (each class in school)
- Mandatory reading list for each class
- Add book(s) to each grade's reading list
- Remove book(s) from each grade's reading list- 
- \*Copy reading list from one grade to another?\*
- \*Add several books to compulsory reading list at once\*

### Book labels/keywords management
- List of books (book information, assigned labels)
- Add label(s)
- Remove label(s)
- Search books via different parameters (\*title, year, author, label\*)
- Autocomplete in search (automatic recommendations when searching)
- \*Add one or several labels at once for multiple books - for all that search finds. (e.q. label 'it-education' for all Bob Martin's books)\*

### TODO:
- **To generate reading recommendations based on gender and age we need reading preferences from lots of readers (difficult, unlikely) or it is needed to add books manually for each target group (e.q. 12-14, Harry Potter). Could it be done by keywords (less work for library employees)? Age based book recommenndations should be a point of discussion **

# Android application

## Start application
- If previously used, last used preferences will be used (school, search filters, etc)

## See your own mandatory reading list
- Choose school (and grade). Selection will be saved locally into user's mobile
- If previously searched, load automatically samel school's \*(grade)\* list
- Display mandatory reading list, links for books additional information page

## Reading recommendations
- Find similar books (based on labels, author, genre, etc)
- Search books via labels
- Search books via age groups  (\*pre-school, primary, basic, secondary schol- list in coordination\*). Search is based on age-specifc labels

## See book's additional information (for both, books in compulsory reading list and recommended books as well)
- \*Displays existing information, exact information to be portrayed will become clear when we can see the data.\*

## General functional requirements
- Back button works on every page (user does not have to repeat inquiries)
- Application supports mobile resolutions HERE::::::::
- \*Application could save mandatory reading list accompanied by detailed book's information alongside with reading recommendations into users mobile phone so they would be accessible without internet connection.\*
- \*Support different android versions: Konkreetsed versioonid või versioonivahemikud välja tuua ja rakenduse toimivuses veenduda!\*
- \*Error messages when application is used without internet connection\*
- \*Do we have a Google Play account where to upload this application?\*

### TODO:
- Google Play account, where to upload application?

### TODO (IDEAS):
- If we could get book titles also in English, we would would have much more data to use