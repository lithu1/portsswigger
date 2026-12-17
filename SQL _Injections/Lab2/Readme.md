# SQL Injection (SQLi) – Login Authentication Bypass

## 🎯 Goal
Understand how SQL Injection can bypass login authentication and access an administrator account.

## 1. Normal SQL Query

```sql
SELECT firstname FROM user
WHERE username = 'admin'
AND password = 'admin';
```

The database checks whether the username and password match.

## 2. Testing & Analysis

### Test 1: Normal Login
- Username: `admin`
- Password: `admin`
- Result: Application checks the credentials.

### Test 2: Single Quote (`'`)
- Username: `'`
- Password: `admin`
- Result: **Internal Server Error (500)**

**Observation:** The application may not handle special characters properly. This could indicate SQL Injection.

### Test 3: Lab Hint – Administrator Login

**Hint provided by the lab:**

```text
administrator
```

**Purpose:** The lab suggests targeting the administrator account.

**SQL comment concept:**

```text
' --
```

- `'` – Closes the SQL string.
- `--` – Comments out the remaining SQL query.

## 3. Quick Revision

| Symbol / Term | Meaning |
|---|---|
| `'` | Closes an SQL string |
| `--` | SQL comment operator |
| 500 Error | Internal Server Error |
| SQLi | SQL Injection |
| administrator | Username suggested by the lab |

## 4. Prevention
1. Use parameterized queries.
2. Validate user input.
3. Avoid directly concatenating user input into SQL queries.
4. Hide detailed database errors.

## 5. Key Takeaway

SQL Injection occurs when an application treats untrusted user input as part of an SQL command.


<img width="1366" height="720" alt="Screenshot 2026-12-17 164118" src="https://github.com/user-attachments/assets/e5f7cea6-d31d-43f9-97b8-e84c2f99d0fa" />


**Remember:** Single quote → Check input handling → SQL comment → Test authentication bypass.



