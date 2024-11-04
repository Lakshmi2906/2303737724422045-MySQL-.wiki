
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

![Screenshot 2024-11-04 211821](https://github.com/user-attachments/assets/2dc8b568-944e-4576-9f5d-f0b879f6c4ca)


AGGREGATE FUNCTIONS:

SELECT COUNT(*) FROM song;

![Screenshot 2024-11-04 211924](https://github.com/user-attachments/assets/8fa8dfdc-b0be-464c-84af-b40e89b94b93)


SELECT AVG(singer_salary) FROM song;

![Screenshot 2024-11-04 211947](https://github.com/user-attachments/assets/46cc7552-07d8-44db-8ea0-cd9cec3eda6e)


SELECT AVG(singer_salary)

FROM song

WHERE genre="Melody";

![Screenshot 2024-11-04 212016](https://github.com/user-attachments/assets/b782b6e0-a826-41ac-bebc-db205c5d85aa)


SELECT SUM(singer_salary)

FROM song

WHERE genre="classical music";

![Screenshot 2024-11-04 212041](https://github.com/user-attachments/assets/86037be9-93c2-499f-a9a2-1af7cb0923a9)

SELECT * FROM song

WHERE singer_salary = (SELECT MAX(singer_salary)

FROM song);

![Screenshot 2024-11-04 212119](https://github.com/user-attachments/assets/893af0b2-bfbc-4070-a93e-cd3442d2bb87)

SELECT MIN(singer_salary) FROM song;

![Screenshot 2024-11-04 212142](https://github.com/user-attachments/assets/c8afed68-a9ab-4f5d-9024-b258ce99a02c)

SELECT UCASE(singer_name), singer_salary

FROM song;

![Screenshot 2024-11-04 191339](https://github.com/user-attachments/assets/f4635dd5-7a3d-465d-af49-07202dfb9742)

SELECT singer_name, CHAR_LENGTH(singer_name)

FROM song;

![Screenshot 2024-11-04 191209](https://github.com/user-attachments/assets/55e8f4d1-bedb-4f51-941d-06dca50a0af4)

SELECT singer_name, CONCAT("RS.", singer_salary)

FROM song;

![Screenshot 2024-11-04 191237](https://github.com/user-attachments/assets/ed38f9df-3078-4cc1-a8af-465a81f668fa)

SELECT singer_name, CONCAT("RS.", FORMAT (singer_salary,))

FROM song;

![Screenshot 2024-11-04 191307](https://github.com/user-attachments/assets/9803b08f-257e-4514-a0ae-8a9355222c09)


SELECT singer_name, LEFT (genre, 4)

FROM song;

![Screenshot 2024-11-04 191339](https://github.com/user-attachments/assets/224c9e99-c636-4f4a-94c4-6502f62ce471)


DATE FORMAT:

ALTER TABLE song ADD COLUMN working_Date DATE;

![Screenshot 2024-11-04 191447](https://github.com/user-attachments/assets/372359de-7587-4648-a28c-7c745e16d671)

UPDATE song

SET working_Date="2012-10-07";

UPDATE song

SET working_Date="2014-10-05"

WHERE genre = "Melody";

SELECT NOW();

![Screenshot 2024-11-04 191550](https://github.com/user-attachments/assets/53fa49c2-b9f4-4b91-8cc6-430469187cb4)

SELECT DATE(NOW());

![Screenshot 2024-11-04 191631](https://github.com/user-attachments/assets/6cb619ee-b464-43f1-b9c8-af37e919bb6c)

SELECT CURDATE();

![Screenshot 2024-11-04 191655](https://github.com/user-attachments/assets/e6a7cdd9-d5b1-4573-a1aa-f126ce248c5b)

SELECT DATE_FORMAT(CURDATE(), '%d/%m/%Y');

![Screenshot 2024-11-04 191726](https://github.com/user-attachments/assets/f0015ade-f4f4-423d-9419-c643eccf513c)

SELECT DATEDIFF(CURDATE(), '2020-01-01') DAYS;

![Screenshot 2024-11-04 191754](https://github.com/user-attachments/assets/dee593bd-3b93-4705-b948-a720a7d8dae3)

GROUP BY USING HAVING:

SELECT genre, FORMAT (AVG(singer_salary),) avg_sal

FROM song

GROUP BY genre;

![Screenshot 2024-11-04 191824](https://github.com/user-attachments/assets/e205779a-1a96-410a-8708-8af625eec6ff)


SELECT genre, COUNT (singer_id) count

FROM song

GROUP BY genre;

![Screenshot 2024-11-04 191849](https://github.com/user-attachments/assets/ca3110fd-2883-4fe3-8daa-28da82adf58b)


SELECT genre, COUNT (song_id) AS count

FROM song

GROUP BY genre

HAVING COUNT (song_id)>1;

![Screenshot 2024-11-04 191926](https://github.com/user-attachments/assets/3f1da65d-ca26-4eef-b726-d3664b224846)

SELECT genre, COUNT (song_id) AS count

FROM song

GROUP BY genre

HAVING COUNT (song_id)>1

ORDER BY genre;

![Screenshot 2024-11-04 192039](https://github.com/user-attachments/assets/31054cba-b61e-41e8-b7e0-668b5aa46c00)


SELECT genre, COUNT (song_id) AS count

FROM song

GROUP BY genre

HAVING COUNT (song_id)>1

ORDER BY COUNT(song_id) DESC;

![Screenshot 2024-11-04 192039](https://github.com/user-attachments/assets/fc4647a0-9c70-4ae8-8e3b-37f62bc1b8c0)

SELECT genre, COUNT (song_id) AS count

FROM song

WHERE singer_salary<50000

GROUP BY genre

HAVING COUNT (song_id)>1

ORDER BY COUNT (song_id) DESC;

![Screenshot 2024-11-04 192114](https://github.com/user-attachments/assets/d8fa269f-3190-4d99-8baf-d1037fd05942)



CONSTRAINTS:

CREATE TABLE song (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20) DEFAULT 'unassigned',

singer_salary INT,

pan VARCHAR(10) UNIQUE,

CHECK (singer_salary>50000));

![Screenshot 2024-11-04 192220](https://github.com/user-attachments/assets/b97ca504-6528-4f70-8ee4-8ebb018a9d26)


INSERT INTO song(singer_name, singer_salary) VALUES ('Ramya,1000000);

INSERT INTO song(singer_name,singer_salary) VALUES ('Riya',10000);

SELECT * FROM song;

![Screenshot 2024-11-04 192423](https://github.com/user-attachments/assets/77281a48-6399-4a8d-ab6d-d444cde1fde6)






FOREIGN KEY:

CREATE TABLE branch (

branch_id INT PRIMARY KEY AUTO_INCREMENT,

br_name VARCHAR(30) NOT NULL,

addr VARCHAR(200));

![Screenshot 2024-11-04 192601](https://github.com/user-attachments/assets/b0c71f5f-b532-4581-97d1-db734e8920fa)


CREATE TABLE song (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20) DEFAULT 'unassigned',

singer_salary INT,

branch_id int,

pan VARCHAR(10) UNIQUE,

CONSTRAINT FK_branchId FOREIGN KEY (branch_id) REFERENCES branch (branch_id));

![Screenshot 2024-11-04 192718](https://github.com/user-attachments/assets/6a2a8e2a-ed35-4697-ba58-13c2c8c9b2df)


ALTER TABLE song

DROP FOREIGN KEY FK_branchId;






INDEX:

SHOW INDEX FROM song;

![Screenshot 2024-11-04 192817](https://github.com/user-attachments/assets/461f75da-0623-471f-80fc-907f13f29815)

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

![Screenshot 2024-11-04 193455](https://github.com/user-attachments/assets/7daa6589-c7b2-4ea0-bba0-61b0e5a0a1b5)

CREATE TABLE song2 (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20),

singer_salary INT,

branch_id INT,

CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch (branch_id)

ON DELETE SET NULL

);

![Screenshot 2024-11-04 193529](https://github.com/user-attachments/assets/2de64c6b-659a-4482-9bb6-a93905931895)



JOIN:

CREATE TABLE branch(

branch_id INT PRIMARY KEY AUTO_INCREMENT,

br_name VARCHAR(30) NOT NULL,

addr VARCHAR(200));

![Screenshot 2024-11-04 193529](https://github.com/user-attachments/assets/a9541680-55bd-4165-8b34-5a9f0879a8b9)

CREATE TABLE song (

singer_id INT PRIMARY KEY AUTO_INCREMENT,

singer_name VARCHAR(30) NOT NULL,

genre VARCHAR(20) DEFAULT 'unassigned',

singer_salary INT,

branch_id int,

CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch (branch_id));

SELECT * FROM song;

![Screenshot 2024-11-04 193455](https://github.com/user-attachments/assets/5a7fd279-245b-436a-82c0-ec26a6115f00)

SELECT * FROM branch;

![Screenshot 2024-11-04 194742](https://github.com/user-attachments/assets/c1c2742a-2c53-427c-8f68-99b21387b1c5)

SELECT song.singer_id,song.singer_name,song-genre, branch.br_name

FROM song

INNER JOIN branch

ON song.branch_id=branch.branch_id

ORDER BY song_id;

![Screenshot 2024-11-04 194826](https://github.com/user-attachments/assets/2063fccc-ff3a-468d-ab1c-6e48240e06fa)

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

![Screenshot 2024-11-04 194942](https://github.com/user-attachments/assets/20b7b9bb-0573-458d-92b4-ba1098edc43e)


SELECT song.song_id,song.singer_name,song-genre, branch.br_name

FROM song

LEFT JOIN branch

ON song.branch_id=branch.branch_id

ORDER BY song_id;

![Screenshot 2024-11-04 195228](https://github.com/user-attachments/assets/88e9e849-3b54-41a3-b01c-246309a7c1ee)


SELECT song.song_id,song.singer_name, song genre, branch.br_name

FROM song

CROSS JOIN branch;

![Screenshot 2024-11-04 195445](https://github.com/user-attachments/assets/65ee68c3-b57e-41cf-a36c-3e3ee23ffa37)


SELECT b.br_name,COUNT(s.song_id)

FROM branch as b

JOIN song as s

ON b.branch_id = s.branch_id

GROUP BY s.branch_id;

![Screenshot 2024-11-04 195634](https://github.com/user-attachments/assets/16a98b27-32b5-4ad9-b4e3-08569d7cf43c)




WHERE:


SELECT * FROM song

WHERE branch_id= (SELECT branch_id

FROM branch

WHERE br_name="Chennai");

![Screenshot 2024-11-04 214849](https://github.com/user-attachments/assets/4fcdf098-7072-495d-aa16-7ed4b22697c3)

SELECT * FROM song

WHERE salary (SELECT MIN(singer_salary)

FROM song);

![Screenshot 2024-11-04 200401](https://github.com/user-attachments/assets/4accbf2d-d0be-41c8-91a5-1eba8698e12c)

SELECT branch_id,br_name

FROM branch

WHERE EXISTS

(SELECT * FROM song

WHERE genre="Melody" AND branch.branch_id = song.branch_id);

![Screenshot 2024-11-04 200458](https://github.com/user-attachments/assets/a301d1ca-23d3-47eb-8cde-13aec3e871e3)

SELECT branch_id,br_name

FROM branch

WHERE branch_id ANY

(SELECT branch_id FROM song

WHERE salary>50000);

![Screenshot 2024-11-04 200550](https://github.com/user-attachments/assets/fa936da0-d1a6-4ee9-98e6-e2686d021c7e)

SELECT * FROM song

WHERE branch_id <> ALL (SELECT branch_id FROM branch WHERE br_name IN ("Chennai", "Coimbatore"));


![Screenshot 2024-11-04 200614](https://github.com/user-attachments/assets/82ef0390-b169-438e-a796-b82a500f2201)

VIEW:

CREATE VIEW song_br

AS

SELECT song.singer_id,song.singer_name,song.genre,branch.br_name

FROM song

INNER JOIN branch

ON song.branch_id=branch.branch_id

ORDER BY singer_id;

SELECT * FROM song_br; 

![Screenshot 2024-11-04 200720](https://github.com/user-attachments/assets/9061126e-6d1b-4fdc-bdb7-889172b08f42)

DROP VIEW song_br; 

CREATE OR REPLACE VIEW song_br  

AS 

SELECT song.singer_id,song.singer_name,song.genre,branch.br_name

FROM song

INNER JOIN branch

ON song.branch_id=branch.branch_id;
