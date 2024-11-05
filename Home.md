1)
create table student(
  id int primary key,
  name varchar(20),
  gpa decimal(2,2));
![Screenshot_2024-11-04-13-55-28-34_40deb401b9ffe8e1df2f1cc5ba480b12~2](https://github.com/user-attachments/assets/a28443df-24ca-4399-bf13-bd654f626b58)
2)
ALTER table student add department varchar(10);
![Screenshot_2024-11-04-18-41-26-64_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/0819104f-c4dd-49c4-adb8-95d458650024)
3)
ALTER table student drop department;
![Screenshot_2024-11-04-18-42-59-36_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/18a1f7fa-91fc-4d7b-b3b4-fb86ebc5ee94)
4)
insert into student values(1,"Riya",8.5);
 insert into student values(2,"Menaga",8.9);
 insert into student values(3,"Sneka",7.5);
![Screenshot_2024-11-04-18-44-22-26_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/92c99b9b-6bce-4295-998c-390e8e7e5e54)
5)
insert into student values(4,"Mathi",9.0),(5,"Preethi",7.1),(6,"Meera",8.2);
![Screenshot_2024-11-04-18-45-58-43_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/6194400a-7df2-4ba5-9c7b-9a2ec9c33ae5)
6)
insert into student(id,name) values(7,"Shree");
![Screenshot_2024-11-04-18-47-30-39_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/0bddc1df-02b6-490d-b51a-1a93c718ffaf)
7)
select *from student;
![Screenshot_2024-11-04-18-49-51-69_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/e353c009-ed4c-4874-91c9-d62dfbbc8190)
select id,name from student;
![Screenshot_2024-11-04-18-53-09-36_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/6b8ba6c7-f78f-400b-a10d-291473996e96)
**WHERE CLAUSE AND CONDITIONS**
8)
create table employee(
emp_id int,
ename varchar(20),
job varchar(30),
salary int);
insert into employee values(1,'Priya','Teacher',55000);
insert into employee values(2,'Deva','Engineer',80000);
insert into employee values(3,'Mathi','HR',90000);
insert into employee values(4,'Pooja','CEO',95000);
insert into employee values(5,'Preethi','Manager',58000);
insert into employee values(6,'Dharshini','Dentist',60000);
insert into employee values(7,'Sneha','HR',85000);
insert into employee values(8,'Rithani','Professor',92000);
insert into employee values(9,'Shree','Manager',57000);
insert into employee values(10,'Swetha','CEO',95000);
![Screenshot_2024-11-04-18-55-14-36_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/3f508c4d-7a3e-45dd-a300-bc08c20cd588)
9)
select * from employee
where ename="Dharshini";
![Screenshot_2024-11-04-18-58-45-37_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/5ce88b4f-b714-4490-bdda-7f8730c7d512)
10)
select * from employee
where ename<>"Dharshini";
![Screenshot_2024-11-04-19-00-41-19_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/ee165189-97ce-45fe-9715-54c0ead916be)
11)
select emp_id,ename from employee
where ename<>"Dharshini";
![Screenshot_2024-11-04-19-02-23-56_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/ecde40a7-b28b-44a6-aa40-e98b0adee300)
12)
select * from employee
where salary>80000;
![Screenshot_2024-11-04-19-04-05-06_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/211a18da-ec64-4bd3-b5c4-9463a8ec2aa8)
13)
select * from employee
where salary<60000 and job="Manager";
![Screenshot_2024-11-04-19-05-36-78_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/f480c320-f765-4bba-8f18-b085ac952e7c)
14)
select * from employee
where job="Manager"or job="HR";
![Screenshot_2024-11-04-19-07-15-48_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/72a8b941-f489-43d5-a989-8a4717036fb0)
15)
select * from employee
where job in ("HR","CEO");
![Screenshot_2024-11-04-19-08-32-52_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/55501362-7fdc-4200-a3c4-ee6a11756a06)
16)
select * from employee
where job NOT IN ("CEO","Manager");
![Screenshot_2024-11-04-19-11-01-92_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/5717ae76-4828-4bcd-b4c0-40096aa6f914)
17)
select * from employee
where salary between 60000 and 90000;
![Screenshot_2024-11-04-19-13-14-31_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/714df407-8e8f-416c-9e3b-a9f3b0f5e0ee)
18)
select * from employee
limit 5;
![Screenshot_2024-11-04-19-14-27-85_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/a88adef1-28ed-4dfc-b620-cda206663f51)
19)
select * from employee
where ename like 'D%';
![Screenshot_2024-11-04-19-15-38-11_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/4e44bd2c-cb61-4967-87aa-709b3915e58e)
20)
select * from employee
where ename not like 'D%';
![Screenshot_2024-11-04-19-17-08-20_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/1fb25bf0-56a4-4223-bc8c-153515982e4e)
21)
select * from employee
where ename  like 'S%A';
![Screenshot_2024-11-04-19-18-14-37_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/0b7c387f-d069-44b4-8690-d41a76185302)
22)
select * from employee
where ename  like '%i%';
![Screenshot_2024-11-04-19-43-05-05_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/9fa62f3b-6057-4cd4-a72c-1657f1e21e90)
23)
select * from employee
where ename  like '__i%';
![Screenshot_2024-11-04-19-45-22-63_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/de60cb70-dd6e-45bc-91c1-375b7344e61e)
24)
update employee set job="scientist";
![Screenshot_2024-11-04-19-48-34-98_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/9476a729-905b-4412-8307-9496ac227b62)
25)
update employee set job="Scientist" where job="Dentist";
![Screenshot_2024-11-04-19-50-34-37_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/7b529a66-d453-4ae9-a678-4c35c8e0ee82)
26)
delete from employee where emp_id=10;
![Screenshot_2024-11-04-19-53-14-76_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/f549c989-65cb-4e01-ba0c-0591580179ac)
**Distinct and Order by**
27)
select distinct job from employee
![Screenshot_2024-11-04-19-56-53-00_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/813aff59-ce41-40dd-a969-75526d9857c3)
28)
select * from employee
order by ename;
![Screenshot_2024-11-04-19-59-29-40_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/2bd3472f-2fda-4baf-831b-4fd7804d0f79)
29)
select * from employee
order by salary desc;
![Screenshot_2024-11-04-20-03-39-05_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/d7c22497-cd26-49bc-aac6-2171a5618ead)
30)
select * from employee
order by salary ,job; 
![Screenshot_2024-11-04-20-05-49-98_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/def0db9a-fcf5-41f2-ab45-9a56fa21006e)
31)
select * from employee
where job="Manager"
order by salary;
![Screenshot_2024-11-04-20-07-51-03_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/e6bd5eea-ba50-4c08-aee4-87112b498480)
32)
select * from employee
order by job;
![Screenshot_2024-11-04-20-07-51-03_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/e27aac03-cd98-4a3f-bd56-c123ed0be34d)
33)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END);
![Screenshot_2024-11-04-20-12-35-93_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/ba0d3283-8002-480e-9567-957275caf48f)
34)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END),ename;
![Screenshot_2024-11-04-20-15-19-42_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/fa65014a-cbdc-471a-a210-52ff1c383252)
**FUNCTIONS IN SQL**
**Aggregate functions**
35)
![Screenshot_2024-11-04-20-17-44-41_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/e4bc21d2-3c4e-4a6b-948c-5bc701f16ab6)
select count(*) from employee;
36)
select count(*)total_employees from employee;
![Screenshot_2024-11-04-20-19-34-04_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/cb8fa240-32b4-453e-a42e-c47c7156c512)
37)
select COUNT(*)TOTAL_HR from employee
where job="HR";
![Screenshot_2024-11-04-20-20-39-54_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/3706339f-62e2-49b0-9978-049101e63a9b)
38)
select avg(salary) from employee 
where job="HR";
![Screenshot_2024-11-04-20-24-41-01_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/5a1cff43-a7fe-4bde-9bab-7c7a51eb674d)
39)
select sum(salary) from employee 
where job="Manager";
![Screenshot_2024-11-04-20-28-05-89_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/4a42c5d9-9ec4-4dfd-9be9-f1d162409c07)
40)
select max(salary) from employee;
![Screenshot_2024-11-04-20-30-57-65_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/d3f21586-25ab-4bfb-acf2-b03e3e995274)
41)
select min(salary) from employee;
![Screenshot_2024-11-04-20-48-14-07_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/9c368a65-e453-4930-b720-6ff19f698d3a)
**String functions**
42)
select ename,format(salary,0) salary from employee;
![Screenshot_2024-11-04-20-50-18-81_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/0e02bad8-8ba5-402f-a630-289f6829a030)
43)
select ucase(ename) name,salary from employee;
44)
select ename,char_length(ename) char_count from employee;
45)
select ename,concat("Rs",salary) from employee;
46)
select ename,left(job,3) from employee;
**DATE AND Date functions in sql**
47)
alter table employee add column hire_date date;
![Screenshot_2024-11-05-14-45-01-32_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/b3d5bcba-519a-497e-b0dd-fc19a5a076b5)
48)
update employee set hire_date="2005-08-18";
![Screenshot_2024-11-05-14-46-32-23_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/bef6d86b-d8b8-49b4-a252-e6bc4f35c4ab)
49)
update employee set hire_date="2017-01-11"
where job="Manager";
![Screenshot_2024-11-05-14-48-20-40_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/2e6f6c79-05c8-43ee-a8b7-f13233ea5cbf)
50)
select now();
to display current time
51)
select date();
![Screenshot_2024-11-05-14-49-48-99_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/883ba750-b75c-45d1-9579-31cb3c7fce03)
52)
select date_format(date(),"%d/%m/%y");
to format the date as date/month/year
53)
select datediff(curdate(),"2017-01-11");
54)
select date_add(curdate(),interval 1 day)as"After one day";
select date_add(curdate(),interval 1 week)as"After one week";
**GROUP BY AND HAVING**
55)
select job,avg(salary) from employee group by job;
![Screenshot_2024-11-05-14-51-36-52_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/659f895d-5542-4d41-b24a-776f17c97b38)
56)
select job,count(emp_id) from employee group by job;
![Screenshot_2024-11-05-14-52-52-16_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/eac2fe1e-07ec-4efa-b100-6a21bb413a9f)
57)
select job,salary from employee group by job;
![Screenshot_2024-11-05-14-57-37-03_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/c0b60ea5-1dbf-4ffc-9598-74ca3b7e327e)
58)
select job,ename from employee group by job;
![Screenshot_2024-11-05-14-58-37-24_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/eda70899-e0b7-453e-b049-9e9b57b3905d)
59)
select job,count(emp_id) from employee group by job
having count(emp_id)>1;
![Screenshot_2024-11-05-14-59-34-88_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/d065989d-d106-4495-ac5b-9e37fffb645f)
60)
select job,count(emp_id) from employee group by job
having count(emp_id)>1
order by job
![Screenshot_2024-11-05-15-01-11-42_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/4d2dd8b8-6090-43b9-aab0-388902c12b76)
61)
select job,count(emp_id) from employee where salary>80000 group by job
having count(emp_id)>1
order by job;
![Screenshot_2024-11-05-15-02-37-09_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/2b9d6dcb-0d7e-4e50-af28-6e2485a9549c)
62)
create table employee(
emp_id int AUTO_INCREMENT,
ename varchar(20) not null,
job varchar(30) default 'unassigned',
salary int,
pan varchar(30) unique,
check (salary>50000)
);
![Screenshot_2024-11-05-15-04-27-48_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/5d7519a8-2603-4960-b1da-0cc2440f5363)
63)
alter table employee
modify ename varchar(30) not null;
64)
alter table employee
alter job set default 'unassigned';
65)
alter table employee
alter job drop default;
66)
alter table employee
add constraint check_salary check (salary>50000);
**FOREIGN KEY**
67)
CREATE table branch(
  branch_id int primary key,
  br_name varchar(30) not null,
  addr varchar(150));
insert into Branch values(1,'Salem','17,AST COMPLEX'),(2,'Namakkal','7,Nehru stree'),(3,'Theni','28,Rajaji colony');
![Screenshot_2024-11-05-15-07-53-53_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/ed16cdad-8d22-4cec-a68c-00ba9c1d739e)
68)
create table employee(
emp_id int ,
ename varchar(20),
job varchar(30),
salary int,
branch_id int,
constraint fr_branchid foreign key(branch_id) references branch(branch_id)
);
insert into employee values(1,'Priya','Teacher',55000,2);
insert into employee values(2,'Deva','Engineer',80000,3);
insert into employee values(3,'Mathi','HR',90000,1);
insert into employee values(4,'Pooja','CEO',95000,2);
insert into employee values(5,'Preethi','Manager',58000,3);
insert into employee values(6,'Dharshini','Dentist',60000,1);
insert into employee values(7,'Sneha','HR',85000,2);
insert into employee values(8,'Rithani','Professor',92000,3);
insert into employee values(9,'Shree','Manager',57000,2);
insert into employee values(10,'Swetha','CEO',95000,3);
![Screenshot_2024-11-05-15-09-37-45_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/39f17487-5427-43c6-aa6e-21fa9cb5291b)
**INDEX**
69)
create index name_index on employee(ename);
creating index
70)
alter table 
drop index name_index;**ON DELETE**
71)
delete from Branch where branch_id=2;72)
![Screenshot_2024-11-05-15-23-12-56_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/2c3629fa-3e28-4424-82c2-2155fdc89ff3)
**JOINS**
72)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
![Screenshot_2024-11-05-15-33-42-75_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/15df975d-ccee-4d03-b263-481a6bb25d40)
73)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee inner join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![Screenshot_2024-11-05-15-33-42-75_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/5205ee96-3462-4e4a-b850-909f83faeade)
74)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee left join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![Screenshot_2024-11-05-15-33-42-75_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/f181e80e-6c68-463e-a4fe-f4d305cffdef)
75)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee cross join Branch
on employee.branch_id=branch.bran
![Screenshot_2024-11-05-15-33-42-75_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/9a52259d-969c-469b-b1f1-c98f4c0a62c5)
ch_id order by employee.emp_id;
76)
select b.br_name,count(e.emp_id)
from branch as b join employee as e
on b.branch_id =e.branch_id 
group by e.branch_id
![Screenshot_2024-11-05-15-04-27-48_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/8fc427e5-146d-4168-b7f5-e3d65041a9a0)
77)
select * from employee
where branch_id=(select branch_id from branch where br_name='Salem');
![Screenshot_2024-11-05-15-33-42-75_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/ebff536b-136d-4f99-80ad-8c7b1f4bce40)
78)
select * from employee
where salary=(select min(salary) from employee);
![Screenshot_2024-11-05-18-16-25-40_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/9e1d1e35-83df-4cd9-a134-430ce0f59b87)
79)
select branch_id,br_name from branch
where exists (select * from employee where job = "Manager" and branch.branch_id=employee.branch_id);
![Screenshot_2024-11-05-18-18-25-50_965bbf4d18d205f782c6b8409c5773a4](https://github.com/user-attachments/assets/9732eb82-f926-44be-ac50-d7ab996f1b28)
80)
select * from branch 
where branch_id= any(
select branch_id from employee  where salary >60000)
![Screenshot_2024-11-05-18-19-40-85_965bbf4d18d205f782c6b8409c5773a4](https://github.com/user-attachments/assets/f9ddf408-f0eb-4e66-8007-4500ae57483d)
81)
select * from employee
where branch_id<>all(
select * from branch 
where br_name="salem");
**VIEWS**
82)
CREATE VIEW emp_br as 
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
select * from emp_br;
![Screenshot_2024-11-05-18-21-39-33_40deb401b9ffe8e1df2f1cc5ba480b12](https://github.com/user-attachments/assets/8c86aaf3-f554-4321-a044-8673dcbf5535)
83)
select * from emp_br
where job ="Manager";
![Screenshot_2024-11-05-18-24-09-75_965bbf4d18d205f782c6b8409c5773a4](https://github.com/user-attachments/assets/fa79e648-e0a2-4d6a-b8bb-e3cc949a8346)
84)
drop view emp_br;