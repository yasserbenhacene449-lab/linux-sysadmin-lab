# Linux Administration — Managing Local Groups

Notes from **Lesson 16: Linux Administration (Manage local groups)** by Eng. Mohamed Tanany (Rocky Linux / RHEL-based environment).

## 1. Core Concepts: User vs. Group

- **User (`UID`)**: An account or identity in the system that logs in, runs commands, and owns files (for example, `mtanany` with `uid=1000`, or `newuser`).
- **Group (`GID`)**: A collection of users used to manage permissions cleanly for multiple users at once instead of configuring each user individually (for example, `sysadmins` with `gid=2000`, `netadmins` with `gid=2001`).
- **Primary vs. Supplementary Groups**: A user has a primary group (`gid` shown by `id` or in `/etc/passwd`) and can also belong to supplementary/additional groups (`groups=...` shown by `id`).
- **File Ownership & Group**: Every file or directory has an owning `user` and an owning `group`. Changing a file's group transfers its group association from the old group to the new one, and group permissions apply according to the file's mode bits (`r`, `w`, `x`).

## 2. Commands & Workflows

### Inspect Groups and Users

```bash
tail -5 /etc/group
tail -1 /etc/passwd
id mtanany
