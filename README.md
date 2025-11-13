Purpose

This script automates creating Linux user accounts from a simple text file. It:

creates users and groups,

creates home directories with correct ownership & permissions,

sets randomly generated passwords for new users,

saves passwords securely,

and logs every action so admins can audit what happened.

Design decisions / Behavior

Input lines: username; group1,group2

Lines beginning with # or empty lines are ignored.

Whitespace is ignored automatically.

For each group listed, the script checks if the group exists; if not, it creates it.

For each username:

If user does not exist: the script creates the user, creates a home directory, sets ownership, sets a random 12-char password, and saves username:password to /var/secure/user_passwords.txt.

If user already exists: the script does not change that user's password. It will add the user to any listed supplementary groups and ensure the home directory exists and has correct ownership and permissions. This avoids overriding existing credentials unintentionally.

All actions (info, warnings, errors) are appended to /var/log/user_management.log.

Both /var/secure/user_passwords.txt and /var/log/user_management.log are created with chmod 600 to limit access to root only.