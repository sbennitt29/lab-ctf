# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested: ' OR '1'='1

Why it worked: Because parameterized queries were not used in the login post function, SQL treats the password as executable SQL. ‘ closes the password string in the SQL query, OR gives an alternative condition, and '1'=1 creates a condition that is always true, ensuring that the password is accepted.


First flag: CTF{single_quotes_are_a_skeleton_key}

## Admin attack

Paste just the username on the empty line between the triple backticks.

```text
admin' --
```

Why it worked: Because parameterized queries were not used in the login post function. SQL treats the username as executable SQL. admin is the account I want to login to, ' closes the username string in the SQL query, and -- comments out the rest of the SQL, including the password check, bypassing the password check.

Admin flag: CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks?

I used parameterized queries using ? placeholders to separate user-given values from the SQL command. This stops both attacks because SQLite treats the user's inputs as a literal password attempt rather than SQL code, preventing inputs in either the username or password field from altering the query or bypassing the password check.