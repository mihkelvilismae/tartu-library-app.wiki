## Code review
## Install test
**Install and build test on Linux (using https://github.com/Karl-Mattias/pdf-to-ePub/wiki/Build-process)**:

Build instructions both for Idea and CLI are very clear and easy to follow, well done!
One minor thing to point out is that your gradle wrapper file is missing execution rights so I can't use "./gradlew build" to build the project:

`$ ls -l gradlew*`

`-rw-rw-r-- 1 tanel tanel 5046 nov   19 11:04 gradlew <-- executing bit missing here`

`-rw-rw-r-- 1 tanel tanel 2314 nov   19 10:47 gradlew.bat`

**Install and build test on Windows**

Instructions were easy to understand and installation went without any problems


## Acceptance test