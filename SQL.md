## Slides

- Relational Databases - Introduction
- Relational Databases - SQL

## Examples

- [[SQL Demo]]
- [[SQL Contact Demo]]

## Videos/Writeups

- [Contact Demo (Video)](https://youtu.be/MZ-YVJETFAA)

## MySQL Accounts

Everyone has been assigned a specific `mysql` account to use for this course. You can lookup your account [on Canvas](https://usfca.instructure.com/courses/1566054/pages/sql-accounts). The username and password are initially the same.

:link: [MySQL Accounts](<https://usfca.instructure.com/courses/1566054/pages/sql-accounts>)

### How to Login

To login from a lab computer (not `stargate`), enter the following at the command prompt:

```bash
mysql -u user## -D user## -h sql.cs.usfca.edu -p
```

Replace `user##` with your assigned username. Enter your password when prompted (same as username at first).

### How to Change Password

After you have logged into your MySQL account, use the following command to change your password:

```
SET PASSWORD = PASSWORD('newpass');
```

where `newpass` is your new password.

**:warning: If you lose your password, you need to ask CS Support to reset your account. I cannot do that for you!**

