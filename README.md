# Merge Conflict Practice

Four small files for creating visible merge conflicts.

| File | What happens when two branches edit it |
|------|----------------------------------------|
| `groceries.txt` | Same line changed on both branches, plus both append to the end: **conflict** |
| `schedule.md` | Same table row changed differently: **conflict** (other rows merge cleanly) |
| `config.ini` | Same setting changed to different values: **conflict** |
| `welcome.txt` | Top edited on one branch, bottom on the other: **merges cleanly** |

```bash
git switch -c branch-a
# edit a file, then
git commit -m "Change from branch A"
git switch main
git switch -c branch-b
# edit the SAME line of the same file differently, then
git commit -m "Change from branch B"
git merge branch-a
```