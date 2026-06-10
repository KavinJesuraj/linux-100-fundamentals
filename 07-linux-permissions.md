# Linux Permissions

## Permission Values

| Permission | Value |
| ---------- | ----- |
| r          | 4     |
| w          | 2     |
| x          | 1     |

## Common Combinations

| Value | Permission |
| ----- | ---------- |
| 7     | rwx        |
| 6     | rw-        |
| 5     | r-x        |
| 4     | r--        |
| 0     | ---        |

---

## chmod

Changes file permissions.

Syntax:

chmod permissions filename

---

### Example 1

chmod 754 file.txt

Owner = rwx

Group = r-x

Others = r--

---

### Example 2

chmod 640 secret.txt

Owner = rw-

Group = r--

Others = ---

Meaning:

- Owner can read and write
- Group can read only
- Others have no permissions

---

### Example 3

chmod 711 script.sh

Owner = rwx

Group = --x

Others = --x

Meaning:

- Owner can read, write, and execute
- Group can execute only
- Others can execute only
