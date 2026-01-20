# Media Manager

## Branch Strategy

This project uses three types of branches:

| Branch Name   | Scope                   | Must be Functional |
|:--------------|:------------------------|:------------------:|
| main          | Latest Release          |        Yes         |
| develop       | Release Ready Features  |        Yes         |
| feature/...   | Features in development |         No         |

``feature/..``-branches must only be merged into develop after they have been thoroughly tested and approved for merging.

``develop`` must be functional at all times and can contain features that have not yet been released.

``main`` contains the code of the latest release

## Commit Strategy

Each commit must follow this structure: `MM-<STORY_KEY> [<TYPE>]: <MESSAGE>`

The commit **TYPE** can be replaced with the following values:

| TYPE | Description                             | Functional Change |
|:---:|:----------------------------------------|:-----------------:|
| MOV | Moving of a file or directory           |         -         |
| UPD | Update of code.                         |         -         |
| REF | Renaming of Files and Directories.      |         -         |
| REN | Renaming of Methods and Variables.      |         -         |
| NEW | Adding of new Files or Functionalities. |         X         |
| FIX | Fixing of a Bug.                        |         X         |
| PRT | Formatting of Code.                     |         -         |
| DEL | Delete a file                           |        /          |

To enforce this add a commit-msg file to your **/.git/hooks** containing the following code:
```
#!/bin/sh

commit_msg_file=$1
commit_msg=$(cat $commit_msg_file)

full_pattern="^((MM-[0-9]+) )(\[([A-Z]{3})\])(: (.{6,}))$"

# Check if commit message is valid
echo "$commit_msg" | grep -Eq "$full_pattern"
isInvalidCommit=$?

if [ $isInvalidCommit -eq 1 ]; then
    echo "ERROR: Invalid commit message format!"
    echo "Expected format: 'MM-<STORY_KEY> [<TYPE>]: <MESSAGE>'."
fi

if [ $isInvalidCommit -eq 1 ]; then
    exit 1
fi
```