- After starting XAMPP and starting apache and mysql modules click the Admin button next to the mysql module.
- Create a new database on the right side.
- Name the database "sp-db" and for the collation "utf8_unicode_ci".
- Click on the SQL tab and paste the following SQL commands and click Go.

CREATE TABLE school (
        id int(11) NOT NULL AUTO_INCREMENT,
        name varchar(50) NOT NULL,
        phone varchar(10) NOT NULL,
        email varchar(50) NOT NULL,
        PRIMARY KEY (id)
);

CREATE TABLE class (
        id int(11) NOT NULL AUTO_INCREMENT,
        school_id int (11) NOT NULL,
        name varchar(20) NOT NULL,
        PRIMARY KEY (id),
        FOREIGN KEY (school_id) REFERENCES school(id)
);

CREATE TABLE book (
        id int(11) NOT NULL AUTO_INCREMENT,
        title varchar(100) NOT NULL,
        author varchar(100) NOT NULL,
        year varchar(4) NOT NULL,
        PRIMARY KEY (id)
);

CREATE TABLE reading_list (
        id int(11) NOT NULL AUTO_INCREMENT,
        class_id int(11) NOT NULL,
        book_id int(11) NOT NULL,
        PRIMARY KEY (id),
        FOREIGN KEY (class_id) REFERENCES class(id),
        FOREIGN KEY (book_id) REFERENCES book(id)
);

CREATE TABLE account ( 
    id int(11) NOT NULL AUTO_INCREMENT, 
    firstname varchar(50) NOT NULL, 
    lastname varchar(50) NOT NULL, 
    email varchar(50) NOT NULL, 
    pass varchar(20) NOT NULL, 
    phone varchar(10) NOT NULL, 
    is_admin tinyint(1) NOT NULL, 
    PRIMARY KEY (id)
);