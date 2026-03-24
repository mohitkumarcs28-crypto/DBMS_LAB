<center><h2>Experiment 1</h2></center>

### 1. Create Employee_master table with data using Employee table.

```sql
CREATE TABLE EMPLOYEE_MASTER AS
SELECT * FROM EMPLOYEE;
```

---

### 2. Delete all records from Employee_master whose DeptNo is 10.

```sql
DELETE FROM EMPLOYEE_MASTER
WHERE DEPTNO = 10;
```

---

### 3. Update 10% increment in salary of DEPTNO 20 in Employee_master.

```sql
UPDATE EMPLOYEE_MASTER
SET SAL = SAL * 1.10
WHERE DEPTNO = 20;
```

---

### 4. Alter SAL column to size 10,2 in Employee_master.

```sql
ALTER TABLE EMPLOYEE_MASTER
MODIFY SAL DECIMAL(10,2);
```

---

### 5. Drop Employee_master table.

```sql
DROP TABLE EMPLOYEE_MASTER;
```
