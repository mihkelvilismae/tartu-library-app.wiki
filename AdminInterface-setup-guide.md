- Download XAMPP
- Open C:\Windows\System32\drivers\etc and edit the "hosts" file and add the line "127.0.0.1 tvp.local"
- Add the following to ___xamp__apacehe_conf/vhosts.conf [reaplace location]

> <VirtualHost tvp.local:80>
> 	DocumentRoot "C:\Users\mihkel\Dropbox\__RAAMATUKOGU\tartu-library-app\AdminInterface"
> 	<Directory "C:\Users\mihkel\Dropbox\__RAAMATUKOGU\tartu-library-app\AdminInterface">
>         Allow from all
>         Require all granted
>     </Directory>
> </VirtualHost>
 
- asd