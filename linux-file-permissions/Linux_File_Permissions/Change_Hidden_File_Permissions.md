# Change Hidden File Permissions

## Linux Command

```bash
chmod u-w,g-w,g+r .project_x.txt
```

## Explanation

This command removes write permission from both the file owner and the group while granting read permission to the group. As a result, both the owner and group can read the file, and no user has write access.

## Result

The file permissions change from:

```text
-rw--w----
```

to:

```text
-r--------
```

This configuration protects the archived file from unauthorized modifications while allowing authorized users to read its contents.