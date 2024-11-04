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