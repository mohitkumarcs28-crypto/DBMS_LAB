<center><h2>Experiment 7</h2></center>

### 1. Compute the number of days remaining in this year.

```sql
SELECT (TO_DATE('31-12-' || TO_CHAR(SYSDATE,'YYYY'),'DD-MM-YYYY')
        - SYSDATE) AS DAYS_REMAINING
FROM DUAL;
```

---

### 2. Find the highest and lowest salaries and the difference between them.

```sql
SELECT MAX(SAL) AS HIGHEST_SALARY,
       MIN(SAL) AS LOWEST_SALARY,
       (MAX(SAL) - MIN(SAL)) AS DIFFERENCE
FROM EMPLOYEE;
```

---

### 3. List employee whose commission is greater than 25% of their salaries.

```sql
SELECT *
FROM EMPLOYEE
WHERE COMM > (SAL * 0.25);
```

---

### 4. Make a query that displays salary in dollar format.

```sql
SELECT ENAME,
       TO_CHAR(SAL,'$9,999.99') AS SALARY_IN_DOLLAR
FROM EMPLOYEE;
```

---

### 5. Create a matrix query to display the job, the salary for that job based on department number, and the total salary for that job for all departments.

```sql
SELECT JOB,
       SUM(DECODE(DEPTNO,10,SAL)) AS DEPT10,
       SUM(DECODE(DEPTNO,20,SAL)) AS DEPT20,
       SUM(DECODE(DEPTNO,30,SAL)) AS DEPT30,
       SUM(SAL) AS TOTAL_SALARY
FROM EMPLOYEE
GROUP BY JOB;
```

---

### 6. Query that will display the total number of employees, and number hired in 1980, 1981, 1982 and 1983.

```sql
SELECT COUNT(*) AS TOTAL_EMPLOYEES,
       SUM(DECODE(TO_CHAR(HIREDATE,'YYYY'),'1980',1,0)) AS "HIRED_1980",
       SUM(DECODE(TO_CHAR(HIREDATE,'YYYY'),'1981',1,0)) AS "HIRED_1981",
       SUM(DECODE(TO_CHAR(HIREDATE,'YYYY'),'1982',1,0)) AS "HIRED_1982",
       SUM(DECODE(TO_CHAR(HIREDATE,'YYYY'),'1983',1,0)) AS "HIRED_1983"
FROM EMPLOYEE;
```

---

### 7. Query to get the last Sunday of any month.

```sql
SELECT NEXT_DAY(LAST_DAY(SYSDATE) - 7,'SUNDAY') AS LAST_SUNDAY
FROM DUAL;
```

---

### 8. Display department numbers and total number of employees working in each department.

```sql
SELECT DEPTNO,
       COUNT(*) AS TOTAL_EMPLOYEES
FROM EMPLOYEE
GROUP BY DEPTNO;
```

---

### 9. Display the various jobs and total number of employees within each job group.

```sql
SELECT JOB,
       COUNT(*) AS TOTAL_EMPLOYEES
FROM EMPLOYEE
GROUP BY JOB;
```

---

### 10. Display the department numbers and total salary for each department.

```sql
SELECT DEPTNO,
       SUM(SAL) AS TOTAL_SALARY
FROM EMPLOYEE
GROUP BY DEPTNO;
```

---
