1)Second Max Salary  
      `select max(salary) from Emp where salary < (select max(salary) from Emp);`
2) Nth Max salary 