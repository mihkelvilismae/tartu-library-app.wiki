# Manual testig.
We are testing on Google Chrome's latest version the administrative interface. Here are listed exact steps how to test each view and their use cases. To check if evertyhing is okay we use google dev tools and check console. 

### User: Add
Click on Users view. Fill in First name, Last name, e-mail, password, telephone number and boolean whether or not administrative user.  Press OK. See if all input data is correct also in the list view. 
**RESULT:** Console looks okay, all needed data is there. 

### User: Delete
Choose one of already existing usres. Press Delete. **RESULT:** User is deleted from the list, console is clean

### School: Add
Click on School view. Press Add.  Fill in Name, telephone and e-mail.  Press OK. See if all input data is correct also in the list view. 
**RESULT:** Console looks okay, all needed data is there. 

### School: Edit
Click on School view. Press Edit.  Change the Name, telephone and e-mail.  Press OK. See if all data is changed in list view. 
**RESULT:** Console looks okay, all needed data is there. 

### School: Delete
Choose one of already existing schools. Press Delete. **RESULT:** School is deleted from the list, console is clean

### Grades: Add
Click on Grade view. Press Add. Schoose a school. Then input grade. Press OK. **RESULT:** Grade is added to that school, console is clean. (Recommendation: to put in a validation check if a grade already exists or not)

### Grades: Edit
Choose one of already existing grades. Change the name of school and grade. Press OK.  **RESULT:** Grade is changed, books assigned to that grade remain the same, console is clean. 

### Grades: Delete
Choose one of already existing grades. Delete this school, Press OK. See if the grade was also removed from Book list view. **RESULT:** Grade was deleted, also from book list view.

### Book list: Add
Click on Book list view. Press Add. Schoose a grade. Then input book. Press OK. **RESULT:** Book is added to grade's book list, console is clean. 

### Book list: Edit
Click on Book list view. Press Edit. Change grade. Press OK. **RESULT:** Console is clean. In list view grade is changed.

### Book list: Delete
Choose one already existing grade from the list. Press delete, see if it is removed from book list. **RESULT:** Console is clean. Grade is removed.

### Book: Add
Click on book view.  Press Add. Choose a book, type language and year. **RESULT:** Console is clean. Book is added to list. (Recommendation: author, keyword, genre add could be integrated into book adding system)

###Book: Edit
Click on book view. Choose one book. Press edit, change name, year, language, input keyword, genre and author. **RESULT:** Console is clean. Changes are added to list.

###Book: Delete
Click on book view. Choose one book. Press Delete, see if book is removed from list. **RESULT:** Console is clean. Books is removed. 







