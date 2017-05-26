Update
===

```
git stash
git pull
git stash apply
```

Add
===

```
git add -A
git commit -am "mesaj tau acilișea"
git push
```

Create Patch
===

```
git add -A
git commit -am "patch name"
git format-patch HEAD~
git reset HEAD~
```

De ce functioneaza?
---

1. `git add -A` - adauga toate fisierele modificate intr-un commit
2. `git commit -am "patch name"` - creeaza un commit (local, pentru ca nu ati dat inca git push - si nici nu o sa dati).
3. `git format-patch HEAD~` - construieste un patch intre HEAD (commit-ul local acum) si HEAD~ (commit-ul anterior).
4. `git reset HEAD~` - reseteaza ultimul commit sa fie de fapt anteriorul (pastrand modificarile) - ca si cum nu ati fi facut primul commit.


Apply Patch
===

```
git am --signoff < "patch name".patch
```