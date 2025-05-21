-- Advanced SQL Commands for Practice in Databricks SQL Warehouse

-- 1. Create Table
drop table if exists employees;
create table employees (
    id INT,
    name STRING,
    department STRING,
    salary INT,
    hire_date DATE
);

-- 2. Insert Sample Data
insert into employees values
(1, 'Alice', 'HR', 5000, '2023-01-10'),
(2, 'Bob', 'IT', 6000, '2023-01-12'),
(3, 'Charlie', 'IT', 6500, '2023-01-13'),
(4, 'David', 'Finance', 7000, '2023-01-11'),
(5, 'Eve', 'HR', 4500, '2023-01-09'),
(6, 'Frank', 'Finance', 8000, '2023-01-15'),
(7, 'Grace', 'IT', 5500, '2023-01-14'),
(8, 'Heidi', 'HR', 5800, '2023-01-08'),
(9, 'Ivan', 'Finance', 7300, '2023-01-12'),
(10, 'Judy', 'IT', 5000, '2023-01-10');

-- 3. Basic Select
select * from employees;

-- 4. Conditional Filtering
select * from employees where salary > 6000;

-- 5. Aggregation
select department, avg(salary) as avg_salary from employees group by department;

-- 6. Window Function: Row Number
select *, row_number() over (partition by department order by salary desc) as rn from employees;

-- 7. Window Function: Rank
select *, rank() over (partition by department order by salary desc) as rnk from employees;

-- 8. Window Function: Dense Rank
select *, dense_rank() over (partition by department order by salary desc) as drnk from employees;

-- 9. Lag and Lead
select name, department, salary, lag(salary) over (partition by department order by hire_date) as prev_salary from employees;

-- 10. Running Total
select name, department, salary, sum(salary) over (partition by department order by hire_date) as running_total from employees;

-- 11. Subquery in WHERE
select * from employees where salary > (select avg(salary) from employees);

-- 12. CTE Usage
with dept_avg as (select department, avg(salary) as avg_sal from employees group by department)
select e.*, d.avg_sal from employees e join dept_avg d on e.department = d.department;

-- 13. Case Statement
select name, salary,
       case when salary < 5000 then 'Low'
            when salary between 5000 and 7000 then 'Medium'
            else 'High' end as salary_band
from employees;

-- 14. String Functions
select name, upper(name) as upper_name, length(name) as name_length from employees;

-- 15. Date Functions
select name, hire_date, current_date() as today, datediff(current_date(), hire_date) as days_worked from employees;

-- 16. Extract Month and Year
select name, month(hire_date) as hire_month, year(hire_date) as hire_year from employees;

-- 17. Inner Join (self join example)
select a.name, b.name as colleague, a.department from employees a join employees b 
  on a.department = b.department and a.id != b.id;

-- 18. Left Join with Null Handling
select e.id, e.name, d.head from employees e left join (select 'HR' as department, 'Anna' as head union all select 'IT', 'John') d
  on e.department = d.department;

-- 19. Grouping Sets
select department, hire_date, avg(salary) from employees
  group by grouping sets ((department), (hire_date));

-- 20. Rollup
select department, hire_date, sum(salary) from employees
  group by rollup(department, hire_date);

-- 21. Cube
select department, hire_date, sum(salary) from employees
  group by cube(department, hire_date);

-- 22. Having Clause
select department, avg(salary) as avg_sal from employees
  group by department having avg(salary) > 6000;

-- 23. Pivot
select * from (select department, month(hire_date) as month, salary from employees)
  pivot (avg(salary) for month in (1,2,3));

-- 24. Unpivot using Stack
select department, metric, value from (
  select department, count(*) as emp_count, avg(salary) as avg_sal from employees group by department
) unpivot_data
  lateral view stack(2, 'emp_count', emp_count, 'avg_sal', avg_sal) as (metric, value);

-- 25. Array of Struct (simulate complex types)
select array(named_struct('name', name, 'salary', salary)) as employee_array from employees;

-- 26. Cross Join
select a.name, b.name as other_name from employees a cross join employees b where a.id < 3 and b.id < 3;

-- 27. Insert-Select
create table if not exists hr_employees as select * from employees where department = 'HR';

-- 28. Update
update employees set salary = salary + 500 where department = 'HR';

-- 29. Delete
delete from employees where salary < 4800;

-- 30. View Creation
create or replace view high_earners as select * from employees where salary > 7000;
