# Lab: Modifying Users and Groups with usermod

**Date:** 2026-11-29
**Environment:** Ubuntu (my VM) · reference lecture uses Debian on VMware
**Reference:** Linux Administration series, Lecture 15 (Modify users and groups)

---

## 🎯 Objective

Modify existing user accounts from the terminal: change the UID and primary group, manage supplementary groups safely, and lock an account.

---

## 1. Inspecting Users and Groups

```bash
groups                 # groups of the current user
groups user4           # groups of another user
# user4 : user4 users

tail -5 /etc/passwd    # last 5 accounts
tail -5 /etc/group     # last 5 groups
```

`/etc/passwd` fields: `name : x : UID : GID : comment : home : shell`

> ⚠️ The file is `/etc/group` (singular). `tail -5 /etc/groups` fails with `No such file or directory`.

---

## 2. Changing a User's UID (`-u`)

```bash
sudo usermod -u 1005 user1
tail -5 /etc/passwd
# user1:x:1005:1001::/home/user1:/bin/sh

sudo usermod -u 1001 user1      # restore the original UID
```

**Observation:** the UID field changes in `/etc/passwd`. The change is easy to reverse, but changing a UID on a real system can affect file ownership, so do it carefully.

---

## 3. Changing the Primary Group (`-g`)

```bash
sudo usermod -g nuser user4
tail -5 /etc/passwd
# user4:x:1004:1003:new user 4,,,:/home/user4:/bin/bash
```

The GID field of `user4` changed from `1004` to `1003` (the GID of group `nuser`).

---

## 4. Supplementary Groups: `-G`, `-aG`, `-rG`

```bash
sudo usermod -G user1,user2 user4
groups user4
# user4 : user4 user1 user2

sudo usermod -G nuser user4
groups user4
# user4 : user4 nuser           ← user1 and user2 are gone

sudo usermod -aG user1,user2 user4
groups user4
# user4 : user4 user1 user2 nuser

sudo usermod -rG nuser user4
groups user4
# user4 : user4 user1 user2
```

| Option | Effect |
|---|---|
| `-G` | **Replaces** all supplementary groups with the list given |
| `-aG` | **Appends** groups and keeps the existing ones |
| `-rG` | **Removes** the user from the listed group(s) |

**Key point:** `-G` without `-a` silently drops groups the user already had. Always use `-aG` to add a group.

---

## 5. Locking an Account (`-L`)

```bash
sudo usermod -L user4
su user4
# Password:
# su: Authentication failure
```

The password is locked, so login with it fails. To check what happened:

```bash
sudo cat /etc/shadow            # locked passwords start with "!"
sudo usermod -U user4           # unlock when needed
```

> A normal user cannot read `/etc/shadow` (`Permission denied`). Typing `/etc/shadow` without `cat` tries to execute the file, which is not what you want.

---

## 6. Orphaned Files After a User Is Removed

```bash
ls /home/user4
# ls: cannot open directory '/home/user4': Permission denied

sudo ls -l /home/user4
# -rw-r--r-- 1 1004 1004 0 Dec 20 02:02 file1
# -rw-r--r-- 1 1004 1004 0 Dec 20 02:04 file2

sudo ls -ld /home/user4
# drwx------ 2 1004 1004 135 Dec 20 02:04 /home/user4
```

**Observation:** the home directory is protected (`drwx------`) so only its owner or root can open it. The owner is shown as the number **1004** instead of a name, which means no account currently has that UID (the screenshot suggests `user4` had been removed while its files stayed). A new user created afterwards may receive the same UID and inherit those files, which is a security risk.

---

## 7. Common Mistakes and Fixes

| Mistake | Result | Fix |
|---|---|---|
| `tail /etc/groups` | `No such file or directory` | Use `/etc/group` |
| `usermod -G` instead of `-aG` | Old groups are removed | Use `-aG` to append |
| Typing `/etc/shadow` as a command | `Permission denied` | `sudo cat /etc/shadow` |
| `su user4` after `usermod -L` | `Authentication failure` | `sudo usermod -U user4` |
| Deleting a user without cleaning files | Orphaned files owned by a bare UID | `userdel -r` or reassign ownership with `chown` |
| Changing a UID without checking | Files may keep the old UID | Check ownership after the change |

---

## 🧪 My Practice (fill in with your own VM results)

```bash
sudo useradd -m -s /bin/bash lab1
sudo useradd -m -s /bin/bash lab2
sudo groupadd team1
sudo groupadd team2

sudo usermod -aG team1 lab1
sudo usermod -G team2 lab1        # watch team1 disappear
groups lab1
sudo usermod -aG team1,team2 lab1
sudo usermod -rG team2 lab1
groups lab1

sudo usermod -L lab2
su lab2                           # authentication failure
sudo usermod -U lab2
```

Cleanup:

```bash
sudo userdel -r lab1
sudo userdel -r lab2
sudo groupdel team1
sudo groupdel team2
```

---

## 📌 Command Summary

| Command | Purpose |
|---|---|
| `groups <user>` | Show a user's groups |
| `tail -5 /etc/passwd` | Show the last accounts |
| `tail -5 /etc/group` | Show the last groups |
| `sudo usermod -u <UID> <user>` | Change UID |
| `sudo usermod -g <group> <user>` | Change primary group |
| `sudo usermod -G g1,g2 <user>` | Replace supplementary groups |
| `sudo usermod -aG g1,g2 <user>` | Append supplementary groups |
| `sudo usermod -rG g1 <user>` | Remove from a group |
| `sudo usermod -L <user>` | Lock the account password |
| `sudo usermod -U <user>` | Unlock the account password |

---

## 💡 Key Takeaways

1. `usermod` changes existing accounts; `useradd` creates new ones.
2. **`-G` replaces, `-aG` appends.** Forgetting the `-a` is the most common mistake.
3. `/etc/passwd` and `/etc/group` show every change immediately.
4. `-L` locks the password, `-U` unlocks it.
5. Numeric owners in `ls -l` mean the account no longer exists; clean up or reassign.
6. Verify every change with `groups`, `id`, or `tail /etc/passwd`.

---

