-- create table employe (
-- id serial,
-- name varchar(100),
-- age int
-- )

-- RENAME TABLE NAME USING "ALTER"
-- alter table employe rename to employee

-- ADD COLUMN USING "ALTER"
-- alter table employee add column email varchar(50);

-- DROP COLUMN USING "ALTER"
-- alter table employee drop column email;

-- RENAMING A COLUMN NAME USING "ALTER"
-- alter table employee rename column name to user_name;

-- MODIFYING CONSTRAINT USING "ALTER"
-- alter table employee alter column user_name type varchar(50);

-- ADD NEW CONSTRAINT USING "ALTER"
-- alter table employee alter column email set not null

-- DROP CONSTRAINT USING "ALTER"
-- alter table employee alter column email drop not null

---

-- SET DEFAULT VALUE USING "ALTER"
-- insert into employee (user_name, age, email) values ('Hujaifa', 3, 'hujaifa@gmail.com')
-- alter table employee alter column email set default 'test@email.com'

-- DROP DEFAULT USING "ALTER"
-- alter table employee alter column email drop default

-- ADD CONSTRAINT (TABLE LEVEL CONSTRAINT), {CUSTOM CONSTRAINT}
-- alter table employee add constraint unique_employee_email unique(email)
-- alter table employee add constraint pk_employee_id primary key(id)

-- DROP CONSTRAINT (TABLE LEVEL CONSTRAINT), {CUSTOM CONSTRAINT}
-- alter table employee drop constraint unique_employee_email;

---

-- CREATE TABLE
-- create table students (
-- student_id serial primary key,
-- first_name varchar(50) not null,
-- last_name varchar(50) not null,
-- age int,
-- grade char(2),
-- course varchar(50),
-- email varchar(100) unique,
-- dob date,
-- blood_group varchar(5),
-- country varchar(50)
-- );

-- INSERT DATA INTO students table
-- INSERT INTO students (
-- first_name,
-- last_name,
-- age,
-- grade,
-- course,
-- email,
-- dob,
-- blood_group,
-- country
-- )
-- VALUES
-- ('Rahim', 'Ahmed', 19, 'A+', 'Computer Science', 'rahim@example.com', '2007-03-15', 'A+', 'Bangladesh'),
-- ('Karim', 'Hossain', 18, 'A', 'Mathematics', 'karim@example.com', '2008-11-20', 'B+', 'Bangladesh'),
-- ('Nusrat', 'Jahan', 20, 'A-', 'Physics', 'nusrat@example.com', '2006-08-09', 'O+', 'Bangladesh'),
-- ('Sadia', 'Akter', 18, 'B+', 'Chemistry', 'sadia@example.com', '2007-12-25', 'AB+', 'Bangladesh'),
-- ('Tanvir', 'Hasan', 18, 'A+', 'English', 'tanvir@example.com', '2008-01-30', 'O-', 'Bangladesh'),
-- ('Arif', 'Khan', 21, 'B', 'Business Studies', 'arif@example.com', '2005-06-12', 'B-', 'India'),
-- ('Mehedi', 'Islam', 19, 'A', 'Computer Science', 'mehedi@example.com', '2007-04-04', 'A+', 'Bangladesh'),
-- ('Sumaiya', 'Rahman', 20, 'A-', 'Biology', 'sumaiya@example.com', '2006-12-01', 'AB-', 'Pakistan'),
-- ('Fahim', 'Chowdhury', 17, 'B+', 'Economics', 'fahim@example.com', '2008-12-30', 'O+', 'Bangladesh'),
-- ('Anika', 'Sultana', 21, 'A+', 'Statistics', 'anika@example.com', '2005-10-18', 'B+', 'Nepal');

-- RETRIVE DATA USING "SELECT"
-- select first_name, age from students;
-- select \* from students;

-- COLUMN ALIAS
-- select first_name as "First Name" from students;
-- select first_name as "First Name", age as user_age from students;

-- SORTING
-- select first_name, blood_group, country, age from students order by age desc
-- select first_name, blood_group, country, age from students order by age asc

-- DISTINCT
-- select distinct country from students
-- select distinct course from students

-- FILTERING

-- = (EQUAL Operator)
-- select \* from students
-- where country = 'Bangladesh';

-- select first_name, age, course, country from students
-- where country = 'Bangladesh';

-- select first_name, age, course, grade from students
-- where grade = 'A';

-- select first_name, age, blood_group from students
-- where blood_group = 'A+'

-- OR Operator
-- select \* from students
-- where country = 'Nepal' or country = 'Bangladesh';

-- select first_name, course, grade, country from students
-- where (grade = 'A' or grade = 'B') and (course = 'Physics' or course = 'Computer Science')

-- AND OPERATOR
-- select \* from students
-- where country = 'Nepal' and age = 21

-- select \* from students
-- where (country = 'Bangladesh' or country = 'Nepal') and age = 21

-- Comparison Operators
-- select \* from students
-- where age > 20;

-- select \* from students
-- where age <= 20;

-- select \* from students
-- where country != 'Nepal'

-- select \* from students
-- where country <> 'India'

-- BETWEEN OPERATOR
-- select \* from students
-- where age between 20 and 22;
-- select distinct age from students

-- IN OPERATOR
-- select \* from students
-- where country = 'Bangladesh' or country = 'India' or country = 'Nepal'

-- select \* from students
-- where country in ('Nepal', 'India', 'Bangladesh')

-- select \* from students
-- where course in ('Computer Science')

-- LIKE OPERATOR
-- select \* from students
-- where first_name like 'A%';

-- select \* from students
-- where first*name like '%a*';

-- select \* from students
-- where first_name like 'A\_\_\_\_';

-- ILIKE OPERATOR (Insensitive)
-- select \* from students
-- where email ilike 'A%';

-- select \* from students
-- where last_name ilike '%n'

-- NOT OPERATOR
-- select \* from students
-- where not country = 'Bangladesh'

-- select \* from students
-- where country != 'Bangladesh'

-- BUILTIN FUNCTIONS (SCALER) AND (AGGREGATE)
-- SCALER = upper, lower, concat, length.

-- select upper(first_name) from students
-- select upper(first_name) as first_name_as_upper, first_name, last_name, age, country from students

-- select lower(first_name) from students

-- select concat(first_name, ' ' ,last_name) as full_name, age, country from students

-- AGGREGATE = avg, max, min, sum, count.

-- select avg(age) as avg_age from students
-- select max(age) as max_age from students
-- select min(age) as min_age from students
-- select sum(age) as sum_of_age from students
-- select count(first_name) from students
-- select count(\*) from students
