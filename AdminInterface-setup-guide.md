- Clone repository
- Download and install [XAMPP 7.0.9](https://www.apachefriends.org/download.html)
- Start XAMPP
- Click on the config button that is next to the apache module and click the first one (httpd.conf).
- Scroll down to the following lines:

> DocumentRoot "C:/xampp/htdocs"

> &lt;Directory "C:/xampp/htdocs"&gt;


- And replace the directory with the repository location:

> DocumentRoot "C:/.../AdminInterface"

> &lt;Directory "C:/.../AdminInterface"&gt;

- Start the Apache and MySQL modules.

- If you use another hostname for the project, you need to set it in AdminInterface/application/config/config.php by replacing 
'http://localhost/' with your hostname
in $config['base_url'] = 'http://localhost/';  
For example:
$config['base_url'] = 'http://tartu-library-app.local/';

- [Create database tables](https://github.com/mihkelvilismae/tartu-library-app/wiki/Database-setup)