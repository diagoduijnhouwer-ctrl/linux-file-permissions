# Change Directory Permissions

## Linux Command

```bash
chmod g-x drafts
```

## Explanation

The command removes execute permission from the group, ensuring that only the file owner can access the `drafts` directory and its contents.

## Result

The directory permissions change from:

```text
drwx--x---
```

to:

```text
drwx------
```

This change follows the principle of least privilege by restricting directory access to the authorized owner only.