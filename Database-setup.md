- After starting XAMPP and starting apache and mysql modules click the Admin button next to the mysql module.
- Create a new database on the right side.
- Name the database "sp-db" and for the collation "utf8_unicode_ci".
- Click on the SQL tab, paste the following commands and click Go.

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
        lang varchar(50) NOT NULL,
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

CREATE TABLE keyword (
        id int(11) NOT NULL AUTO_INCREMENT,
        name varchar(20) NOT NULL,
        PRIMARY KEY (id)
);

CREATE TABLE book_keyword (
        id int(11) NOT NULL AUTO_INCREMENT,
        book_id int(11) NOT NULL,
        keyword_id int(11) NOT NULL,
        PRIMARY KEY (id),
        FOREIGN KEY (book_id) REFERENCES book(id),
        FOREIGN KEY (keyword_id) REFERENCES keyword(id)
);

CREATE TABLE author (
        id int(11) NOT NULL AUTO_INCREMENT,
        firstname varchar(50) NOT NULL,
        lastname varchar(50) NOT NULL,
        PRIMARY KEY (id)
);

CREATE TABLE book_author (
        id int(11) NOT NULL AUTO_INCREMENT,
        book_id int(11) NOT NULL,
        author_id int(11) NOT NULL,
        PRIMARY KEY (id),
        FOREIGN KEY (book_id) REFERENCES book(id),
        FOREIGN KEY (author_id) REFERENCES author(id)
);

CREATE TABLE genre (
        id int(11) NOT NULL AUTO_INCREMENT,
        name varchar(50) NOT NULL,
        PRIMARY KEY (id)
);

CREATE TABLE book_genre (
        id int(11) NOT NULL AUTO_INCREMENT,
        book_id int(11) NOT NULL,
        genre_id int(11) NOT NULL,
        PRIMARY KEY (id),
        FOREIGN KEY (book_id) REFERENCES book(id),
        FOREIGN KEY (genre_id) REFERENCES genre(id)
);

INSERT INTO school (id, name, phone, email) VALUES (1, 'MHG', '7361920', 'kool@mhg.tartu.ee'), (2, 'Jõgevamaa Gümnaasium ', '56813034', 'kool@gymnaasium.ee'), (3, 'Annelinna Gümnaasium', '7461744', 'kool@annelinn.edu.ee');

INSERT INTO book (id, title, lang, year) VALUES (1, 'Harry Potter ja tarkade kivi', 'eesti', '1997'), (2, 'Harry Potter ja saladuste kamber', 'eesti', '1998'), (3, 'Pisuhänd', 'eesti', '1913'), (4, 'Väike prints', 'eesti', '1943'), (5, 'Kuritöö ja karistus', 'eesti', '1866'), (6, 'Kõrboja peremees', 'eesti', '1922'), (7, 'Põrgupõhja uus vanapagan', 'eesti', '1939'), (8, 'Tõde ja õigus I', 'eesti', '1926');

INSERT INTO class (id, school_id, name) VALUES (1, 1, '10'), (2, 1, '11'), (3, 1, '12'), (4, 3, 'G1a'), (5, 3, 'G2a'), (6, 3, 'G3a'), (7, 2, 'J'), (8, 2, 'K'), (9, 2, 'L');

INSERT INTO reading_list (id, class_id, book_id) VALUES (1, 1, 3), (2, 7, 3), (3, 4, 3), (4, 2, 6), (5, 2, 5), (6, 8, 6), (7, 8, 7), (8, 5, 5), (9, 5, 7);

INSERT INTO author (id, firstname, lastname) VALUES
(1, 'J. K.', 'Rowling'),
(2, 'Eduard', 'Vilde'),
(3, 'Antoine', 'Saint-Exupéry'),
(4, 'Fjodor', 'Dostojevski'),
(5, 'Anton Hansen', 'Tammsaare');

INSERT INTO genre (id, name) VALUES
(1, 'Fantaasia'),
(2, 'Muinasjutt'),
(3, 'Romaan');

INSERT INTO book_author (id, book_id, author_id) VALUES
(1, 1, 1),
(2, 2, 1),
(3, 3, 2),
(4, 4, 3),
(5, 5, 4),
(6, 6, 5),
(7, 7, 5),
(8, 8, 5);

INSERT INTO book_genre (id, book_id, genre_id) VALUES
(1, 1, 1),
(2, 2, 1),
(4, 4, 2),
(5, 5, 3),
(6, 6, 3),
(7, 8, 3);