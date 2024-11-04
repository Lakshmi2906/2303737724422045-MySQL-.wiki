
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

![Screenshot 2024-11-04 183737](https://github.com/user-attachments/assets/ba0d098e-c309-493b-8e8e-7de485ee5ea8)

drop table song;

describe song;

![Screenshot 2024-11-04 184025](https://github.com/user-attachments/assets/02c9a750-1b8c-4253-bfff-e2d55c08c92e)

alter table song add genre varchar(100);

alter table song add song_id int(100);

![Screenshot 2024-11-04 184143](https://github.com/user-attachments/assets/8b24d23c-9244-4d70-ad84-758ad84db5ac)

alter table song drop experience;

insert into song values (101, "John", 20000, "Melody", 201);

insert into song values (102, "James", 34000, "Hip Hop", 201);

insert into song values (103, "Abi", 40000,"pop music", 202);

insert into song values (104), "Usha", 50000,"classical music",205);

insert into song values (105,"Suba",55000, "Melody", 203);

insert into song values (106, "Nivetha", 35000, "Folk",203);

insert into song values (107, "Devi", 52000, "carnatic music",206);

insert into song values (108), "Priya", 12000, "Melody", 204);

![Screenshot 2024-11-04 184428](https://github.com/user-attachments/assets/0f951998-ff5b-4226-8aba-2e8c35a4cda7)


WHERE CLAUSE:

SELECT * FROM song
WHERE singer_name = 'Suba';

![Screenshot 2024-11-04 184510](https://github.com/user-attachments/assets/1fbd8e80-f154-47f9-a822-cf1f67a64f9d)

SELECT singer_id, singer_name, singer_salary FROM song
WHERE singer_salary>45000;

![Screenshot 2024-11-04 191043](https://github.com/user-attachments/assets/3b2243dd-2991-4724-bec5-ef2086bf868f)

SELECT singer_id,singer_name, singer_salary FROM song
WHERE singer_salary<40000 AND genre 'Melody';

![Screenshot 2024-11-04 184651](https://github.com/user-attachments/assets/218710eb-7b8f-4d45-bb2b-7490d0a8db24)

SELECT * FROM song
WHERE genre 'Melody' OR genre 'pop music';

![Screenshot 2024-11-04 184730](https://github.com/user-attachments/assets/eedbc62e-2750-4033-97d0-445a9d2c6a76)

SELECT * FROM song
WHERE genre IN ('Melody', 'pop music');

![Screenshot 2024-11-04 184730](https://github.com/user-attachments/assets/eedbc62e-2750-4033-97d0-445a9d2c6a76)

SELECT * FROM song
WHERE genre NOT IN ('Melody', 'Hip Hop');

![Screenshot 2024-11-04 210348](https://github.com/user-attachments/assets/b4e85c12-1efd-4a30-a973-731c87014f1c)

SELECT * FROM song
WHERE singer_salary BETWEEN 35000 AND 50000
LIMIT 2;

![Screenshot 2024-11-04 184911](https://github.com/user-attachments/assets/321a3425-3048-4c7c-8e9c-22137005cc5f)

SELECT * FROM song
LIMIT 2;

![Screenshot 2024-11-04 184940](https://github.com/user-attachments/assets/b6c6aa67-0f73-4237-8cc0-8e2d6b5dec7a)


UPDATE AND DELETE:

UPDATE song
SET genre "Folk" =
WHERE genre = "classical music";


UPDATE song
SET genre "carnatic music" =
WHERE singer_id=101;

![Screenshot 2024-11-04 210505](https://github.com/user-attachments/assets/58186e6a-7915-4ad4-9e42-cc6632d46a65)

DELETE FROM song;

DELETE from song
WHERE singer_id = 102;

![Screenshot 2024-11-04 210614](https://github.com/user-attachments/assets/c1118845-a020-4c49-a078-7a1d43343e21)

SELECT DISTINCT genre FROM song;

![Screenshot 2024-11-04 210708](https://github.com/user-attachments/assets/39da8ad6-6686-4521-8b34-6a2e435cadd7)

ORDERBY:

SELECT * FROM song
ORDER BY singer_salary;

![Screenshot 2024-11-04 210745](https://github.com/user-attachments/assets/0a17b1e4-cde9-4419-a8ab-2d432a059280)

SELECT* FROM song
ORDER BY singer_salary ASC;

![Screenshot 2024-11-04 210816](https://github.com/user-attachments/assets/75dedb1e-76a3-4cfe-8be6-d7917b6c5765)

SELECT * FROM song

ORDER BY singer_salary DESC;

![Screenshot 2024-11-04 210847](https://github.com/user-attachments/assets/ac173f63-6a3d-4d27-a900-b22eb102f8e2)

SELECT * FROM song

WHERE genre="Melody"

ORDER BY genre DESC;

![Screenshot 2024-11-04 210919](https://github.com/user-attachments/assets/299db294-7e41-4f07-8932-55227dbbd734)


SELECT * FROM song

ORDER BY genre, singer_name;

![Screenshot 2024-11-04 210948](https://github.com/user-attachments/assets/2743ec80-e48d-48b0-8539-8815d0e5d30c)


SELECT * FROM song

ORDER BY CASE genre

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



