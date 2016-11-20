Our peer review was done for application called 'PDF to EPUB Converter'. It was determined that the application corresponds to the requirements rather well and also was easily accessible. We made some recommendations to make the application more user-friendly. Those recommendations can been seen under section 'Acceptance testing'. Review was conducted by Tanel Tomson and Ainika Adamson

## Code review

### Poor and inconsistent code style.

Three examples (based on http://www.oracle.com/technetwork/java/codeconventions-150003.pdf):

* Tabs vs spaces - in some files there are both tabs and (4) spaces used to mark indentation. This makes the code ugly in Github and since tab character and 4 spaces are different to Git, can cause problems. Example https://github.com/Karl-Mattias/pdf-to-ePub/blob/3rd-iteration/build.gradle
* Line width - lack of defined maximum line width, made me scroll the code horisontally, which is very inconvenient and wastes time. This class (https://github.com/Karl-Mattias/pdf-to-ePub/blob/3rd-iteration/src/main/java/com/converter/web/FileUploadController.java) has some lines breaked (57), but line 104 is 228 characters wide.
* Inconsistent empty lines inside methods to divide code into sections. https://github.com/Karl-Mattias/pdf-to-ePub/blob/3rd-iteration/src/main/java/com/converter/service/TableExtractionService.java (empty line in the beginning of method, 3 empty lines inside) vs https://github.com/Karl-Mattias/pdf-to-ePub/blob/3rd-iteration/src/main/java/com/converter/service/ImageExtractionService.java (no empty lines).

There are many more inconsistencies, but they can all be generalized as a lack of unified style.

To fix this, you should agree on a code style that all developers are comfortable with (it's not really important here which style you choose, but rather you have a project-wide style) and follow it. Easiest way would be to use formatters available in IDEs (plenty of formatter configurations available for different code style standards; can even set to format code automatically during save/build etc in most ides).

PS! One great book regarding this topic is Clean Code: A Handbook of Agile Software Craftsmanship by Robert C. Martin

### 3rd party licences

You use version 7 of iText, which has an AGPL licence (http://itextpdf.com/Pricing) and your project is closed source at this point.

To fix you can use iText 2 or 4 (old, different API), purchace a licence :) or make your application open source.

### Suppressing exceptions in unit tests

You are effectively suppressing IOException and DocumentException from making the test fail. Console ouput written by printStackTrace() can easily be overlooked when your test doesn't fail.

Possible solution would be to not catch given exceptions (will make the test fail once they are thrown) or if you want to highlight problems with test resource files for example, you could catch those exceptions and throw another with a clear message about the problem to make the test fail.

### Code redundancy, spelling errors

Intellij IDEA built in code inspector revealed many warnings, while most being false-positives, there were some cprrect warnings too. For example:

* Redundant throws clause (exception in method signature is never thrown), multiple files
* Dead (unused) methods, for example FootnoteExtractionService.addRectangle
* Typos, for example "metaTitile", "caluateComplexity", "matadata"

### BUG: PDF documents are not closed

EPubApplicationTests.testFootnoteExtraction gives a warning (also happened while using the real application):
WARN 27293 --- [      Finalizer] org.apache.pdfbox.cos.COSDocument        : Warning: You did not close a PDF Document

See documentation at https://pdfbox.apache.org/docs/2.0.0/javadocs/org/apache/pdfbox/cos/COSDocument.html

### General code impression

Code style was a dealbreaker here, I formatted your entire project before proceeding with the code review.

As of positives, I found the names used in the code very clear and that they made easy to estimate the functionality of classes, methods and variables. Classes and code organisation made sense and understanding the application's inner workings was made easy.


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

As mentioned in the release notes, there are method to split chapters, delete elments, get paragraphs and get headings. However, we would recommend some kind of signs or messages that would make clear what for each step is made for user.

**3. There are all the views necessary for application**

According to functional requirements, all views are present. 

**4. The application estimates input PDF file complexity**

The application seems to estimate PDF file complexity, but we would recommend some additional comment for user about the complexity. For example, how much time could the calculation take. 

**5. The preview for EPUB is accurate**

The preview seems very presentable and useful to see before download. 

**6. User can download EPub file.**

Download does work but we recommend a back button or button for 'Main Page' in case user wants to convert another file

Overall, the release notes express accurately what does work and what need to be worked on. :) We had most misunderstandings regarding the edit mode - for a first time user it was a bit confusing to understand without any messages/help text/tooltips how to behave in edit mode. 