# Change File Permissions

## Linux Command

```bash
chmod o-w project_k.txt
```

## Explanation

The command removes write permission from "others" while keeping the existing permissions for the file owner and group members.

## Result

The file permissions change from:

```text
-rw-rw-rw-
```

to:

```text
-rw-rw-r--
```

This change follows the organization's security policy by preventing unauthorized users from modifying the file.