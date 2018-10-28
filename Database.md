1)Second Max Salary  
`select max(salary) from Emp where salary < (select max(salary) from Emp);`  
2) Nth Max salary  (Example for 4th Max Salary)    
`select salary from (select salary from Emp order by salary desc limit 4) as e order by salary asc limit 1;`  

Other Method  
`select min(salary) from (select salary from Emp order by salary desc limit 4)as e;`

