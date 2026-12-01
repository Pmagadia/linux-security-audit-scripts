# Linux Security Audit Scripts

Team project for CS340 (Operating Systems) at City University of Seattle, Spring 2026.

## What it does

A small set of Bash scripts that run a basic security audit on an Ubuntu system. One script collects information about users and logins, and another checks that information against simple rules and flags anything that looks risky.

## How it works

| Script | What it does |
|---|---|
| `collect.sh` | Gathers user accounts from `/etc/passwd`, who's logged in (`who`), recent logins (`last`), and sudo group members (`getent group sudo`). Saves it to `report.txt`. |
| `analyze.sh` | Checks the collected data and writes the results to `analysis.txt`. |
| `run.sh` | Runs both scripts in order. |

`analyze.sh` currently checks two things:
- **User count:** warns if there are more than 100 accounts, since a normal Ubuntu install has about 40 to 50. A big jump could mean accounts were added without permission.
- **Sudo group:** warns if `root` is in the sudo group, which can create an extra privilege escalation path.

## How to run it

```bash
chmod +x collect.sh analyze.sh run.sh
./run.sh
```

Then check `report.txt` and `analysis.txt`.

## Sample output

```
===== SECURITY ANALYSIS =====
[User Count Check]
- OK: User count normal (48)
[Sudo Group Check]
- OK: sudo group normal
```

## What we learned

- **Permissions matter.** New files aren't executable by default. Running `chmod +x` changed them from `-rw-rw-r--` to `-rwxrwxr-x`, which is what lets Linux run them as programs.
- **Don't assume a tool is installed.** The `last` command wasn't available on our Ubuntu VM until we installed the `wtmpdb` package. A real audit tool has to handle missing tools instead of failing.
- **Use `getent` for lookups.** It works for local accounts and for directory services like LDAP, so it's more reliable than reading files directly.

## Ideas for next steps

- More checks, like world-writable files, SSH settings, and failed login attempts
- Run it automatically on a schedule with `cron`
- Better handling when a command isn't available

## Tools

Bash, Ubuntu (VirtualBox VM), standard Linux utilities (`cut`, `grep`, `getent`, `who`, `last`, `chmod`)

## Files

- `collect.sh`, `analyze.sh`, `run.sh`: the audit scripts
- `CS340_Final_Report.pdf`: the final written report