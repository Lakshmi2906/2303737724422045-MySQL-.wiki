BASIC QUERIES:
create database music;

drop database music;

drop schema music;

drop schema if exists music;

show databases;

show schemas;

show tables;


CREATE,ALTER AND INSERT:
use music;
create table song( singer_id int primary key, singer_name varchar(100), singer_salary int );
drop table song;
describe song;
alter table song add genre varchar(100);
alter table song add song_id int(100);
alter table song drop experience;
insert into song values (101, "John", 20000, "Melody", 201);
insert into song values (102, "James", 34000, "Hip Hop", 201);
insert into song values (103, "Abi", 40000,"pop music", 202);
insert into song values (104), "Usha", 50000,"classical music",205);
insert into song values (105,"Suba",55000, "Melody", 203);
insert into song values (106, "Nivetha", 35000, "Folk",203);
insert into song values (107, "Devi", 52000, "carnatic music",206);
insert into song values (108), "Priya", 12000, "Melody", 204);


WHERE CLAUSE:
SELECT * FROM song
WHERE singer_name = 'Suba';
SELECT singer_id, singer_name, singer_salary FROM song
WHERE singer_salary>45000;
SELECT singer_id,singer_name, singer_salary FROM song
WHERE singer_salary<40000 AND genre 'Melody';
SELECT * FROM song
WHERE genre 'Melody' OR genre 'pop music';
SELECT * FROM song
WHERE genre IN ('Melody', 'pop music');
SELECT * FROM song
WHERE genre NOT IN ('Melody', 'Hip Hop');
SELECT * FROM song
WHERE singer_salary BETWEEN 35000 AND 50000
LIMIT 2;
SELECT * FROM song
LIMIT 2;

UPDATE AND DELETE:
UPDATE song
SET genre "Folk" =
WHERE genre = "classical music";
UPDATE song
SET genre "carnatic music" =
WHERE singer_id=101;
DELETE FROM song;
DELETE from song
WHERE singer_id = 102;
SELECT DISTINCT genre FROM song;


ORDERBY:
SELECT * FROM song
ORDER BY singer_salary;
SELECT* FROM song
ORDER BY singer_salary ASC;

SELECT * FROM song

ORDER BY singer_salary DESC;

SELECT * FROM song

WHERE genre="Melody"

ORDER BY genre DESC;

SELECT * FROM song

ORDER BY genre, singer_name;

SELECT * FROM song

ORDER BY (CASE genre

WHEN 'Melody' THEN 1

WHEN 'classical music' THEN 2

WHEN 'carnatic music' THEN 3

WHEN 'pop music' THEN 4 ELSE 100 END



AGGREGATE FUNCTIONS:

SELECT COUNT(*) FROM song;

SELECT AVG(singer_salary) FROM song;

SELECT AVG(singer_salary)

FROM song

WHERE genre="Melody";

SELECT SUM(singer_salary)

FROM song

WHERE genre="classical music";

SELECT * FROM song

WHERE singer_salary = (SELECT MAX(singer_salary)

FROM song);

SELECT MIN(singer_salary) FROM song;

SELECT UCASE(singer_name), singer_salary

FROM song;

SELECT singer_name, CHAR_LENGTH(singer_name)

FROM song;

SELECT singer_name, CONCAT("RS.", singer_salary)

FROM song;

SELECT singer_name, CONCAT("RS.", FORMAT (singer_salary,))

FROM song;

SELECT singer_name, LEFT (genre, 4)

FROM song;



DATE FORMAT:

ALTER TABLE song ADD COLUMN working_Date DATE;

UPDATE song

SET working_Date="2012-10-07";

UPDATE song

SET working_Date="2014-10-05"

WHERE genre = "Melody";

SELECT NOW();

SELECT DATE(NOW());

SELECT CURDATE();

SELECT DATE_FORMAT(CURDATE(), '%d/%m/%Y');

SELECT DATEDIFF(CURDATE(), '2020-01-01') DAYS;

GROUP BY USING HAVING:

SELECT genre, FORMAT (AVG(singer_salary),) avg_sal

FROM song

GROUP BY genre;

SELECT genre, COUNT (singer_id) count

FROM song

GROUP BY genre;

SELECT genre, COUNT (song_id) AS count

FROM song

GROUP BY genre

HAVING COUNT (song_id)>1;

SELECT genre, COUNT (song_id) AS count

FROM song

GROUP BY genre

HAVING COUNT (song_id)>1

ORDER BY genre;

SELECT genre, COUNT (song_id) AS count

FROM song

GROUP BY genre

HAVING COUNT (song_id)>1

ORDER BY COUNT(song_id) DESC

SELECT genre, COUNT (song_id) AS count

FROM song

WHERE singer_salary<50000

GROUP BY genre

HAVING COUNT (song_id)>1

ORDER BY COUNT (song_id) DESC;




CONSTRAINTS:

CREATE TABLE song (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20) DEFAULT 'unassigned',

singer_salary INT,

pan VARCHAR(10) UNIQUE,

CHECK (singer_salary>50000));

INSERT INTO song(singer_name, singer_salary) VALUES ('Ramya,1000000);

INSERT INTO song(singer_name,singer_salary) VALUES ('Riya',10000);

SELECT * FROM song;







FOREIGN KEY:

CREATE TABLE branch (

branch_id INT PRIMARY KEY AUTO_INCREMENT,

br_name VARCHAR(30) NOT NULL,

addr VARCHAR(200));

CREATE TABLE song (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20) DEFAULT 'unassigned',

singer_salary INT,

branch_id int,

pan VARCHAR(10) UNIQUE,

CONSTRAINT FK_branchId FOREIGN KEY (branch_id) REFERENCES branch (branch_id));

ALTER TABLE song

DROP FOREIGN KEY FK_branchId;






INDEX:

SHOW INDEX FROM song;

CREATE INDEX name_index ON song (singer_name);

ALTER TABLE song

DROP INDEX name_index;

ALTER TABLE song

ADD INDEX(singer_name);




ON DELETE:

CREATE TABLE song1 (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20),

singer_salary INT,

branch_id INT,

CONSTRAINT FK_branchId FOREIGN KEY (branch_id) REFERENCES branch (branch_id)

ON DELETE CASCADE

);

CREATE TABLE song2 (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20),

singer_salary INT,

branch_id INT,

CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch (branch_id)

ON DELETE SET NULL

);




JOIN:

CREATE TABLE branch11(

branch_id INT PRIMARY KEY AUTO_INCREMENT,

br_name VARCHAR(30) NOT NULL,

addr VARCHAR(200));

CREATE TABLE song11 (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20) DEFAULT 'unassigned',

singer_salary INT,

branch_id int,

CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch (branch_id));

SELECT * FROM song;

SELECT * FROM branch;

SELECT song.song_id,song.singer_name,song-genre, branch.br_name

FROM song

INNER JOIN branch

ON song.branch_id=branch.branch_id

ORDER BY song_id;

SELECT song.song_id,song.singer_name,song.genre, branch.br_name

FROM song, branch

WHERE song.branch_id=branch.branch_id

ORDER BY song_id;

SELECT s.song_id,s.singer_name,s.genre,b.br_name

FROM song AS S

INNER JOIN branch AS b

ON s.branch_id=b.branch_id

ORDER BY s.song_id;

SELECT song.song_id,song.singer_name,song-genre, branch.br_name

FROM song

RIGHT JOIN branch

ON song.branch_id=branch.branch_id

ORDER BY song_id;

SELECT song.song_id,song.singer_name,song-genre, branch.br_name

FROM song

LEFT JOIN branch

ON song.branch_id=branch.branch_id

ORDER BY song_id;

SELECT song.song_id,song.singer_name, song genre, branch.br_name

FROM song

CROSS JOIN branch;

SELECT b.br_name,COUNT(s.song_id)

FROM branch as b

JOIN song as s

ON b.branch_id = s.branch_id

GROUP BY s.branch_id;





WHERE:

SELECT * FROM song

WHERE branch_id= (SELECT branch_id

FROM branch

WHERE br_name="Chennai");

SELECT * FROM song

WHERE salary (SELECT MIN(singer_salary)

FROM song);

SELECT branch_id,br_name

FROM branch

WHERE EXISTS

(SELECT * FROM song

WHERE genre="Melody" AND branch.branch_id = song.branch_id);

SELECT branch_id,br_name

FROM branch

WHERE branch_id ANY

(SELECT branch_id FROM song

WHERE salary>50000);

SELECT * FROM song

WHERE branch_id <> ALL (SELECT branch_id FROM branch WHERE br_name IN ("Chennai", "Coimbatore"));



