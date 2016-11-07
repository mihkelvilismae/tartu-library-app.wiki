- Clone repository
- Download and install [XAMPP](https://www.apachefriends.org/download.html)
- Start XAMPP
- Click on the config button that is next to the apache module and click the first one (httpd.conf).
- Scroll down to the following lines:

> DocumentRoot "C:/xampp/htdocs"
> <Directory "C:/xampp/htdocs">

- And replace the directory with the repository location:

> DocumentRoot "C:/.../AdminInterface"
> <Directory "C:/.../AdminInterface">

- Start the Apache and MySQL modules.
- [Create database tables](https://github.com/mihkelvilismae/tartu-library-app/wiki/Database-setup)