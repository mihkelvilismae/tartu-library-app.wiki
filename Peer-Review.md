Our peer review was done for application called 'PDF to EPUB Converter'. It was determined that the application corresponds to the requirements rather well and also was easily accessible. We made some recommendations to make the application more user-friendly. Those recommendations can been seen under section 'Acceptance testing'.

## Code review
## Installation testing
**Install and build test on Linux (using https://github.com/Karl-Mattias/pdf-to-ePub/wiki/Build-process)**:

Build instructions both for Idea and CLI are very clear and easy to follow, well done!
One minor thing to point out is that your gradle wrapper file is missing execution rights so I can't use "./gradlew build" to build the project:

`$ ls -l gradlew*`

`-rw-rw-r-- 1 tanel tanel 5046 nov   19 11:04 gradlew <-- executing bit missing here`

`-rw-rw-r-- 1 tanel tanel 2314 nov   19 10:47 gradlew.bat`

**Install and build test on Windows**

Instructions were easy to understand and installation went without any problems


## Acceptance testing
Tests that were performed:

**1. There is a form for user to fill in metadata.**

The form for metadata is easily explicable and self-evident. It appears after editing is done and everyrthing seems reasonable 

**2. User can manually edit the HTML**

As mentioned in teh release notes, there are method to split chapters, delete elments, get paragraphs and get headings. However, we would recommend some kind of signs or messages that would make clear what for each step of the edit mode is.

**3. There are all the views necessary for application**

According to functional requirements, all views are present. 

**4. The application estimates input PDF file complexity**

The application seems to estimate PDF file complexity, but we would recommend some additional comment for user about the complexity. For example, how much time could the calculation take. 

**5. The preview for EPUB is accurate**

The preview seems very presentable and useful to see before download. 

**6. User can download EPub file.**

Download does work but we recommend a back button or button for 'Main Page' in case user wants to convert another file