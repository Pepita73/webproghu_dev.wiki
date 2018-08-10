# Alapok

Az alapvető struktúra leírása a [Branching modell][branching-modell] oldalon található. Ez az oldal a leggyakoribb esetekre vonatkozó példák gyűjtőhelye, szükség esetén nyugodtan bővíthető.

A példák tiszta working directory-re vonatkoznak, a különböző összeütközések megoldását itt egyelőre nem részletezzük.

# git és git flow

Mivel a "successful" branching modellt próbáljuk követni, a branch-ek kezelésének megkönnyítésére használható a [git flow][git-flow] nevű git "extension" gyűjtemény is. A telepítésére vonatkozó információk a projekt wikijében találhatóak. Ugyanakkor a branch-ek kezelése a hagyományos git parancsokkal is megoldható.

A git flow megfelelő beállítását (fő branch nevek és prefixek) elvégzi a `git clone` után futtatandó `scripts/git-flow-setup.sh` script.

# Hagyományos feladatok megoldása

Ha egy fejlesztéssel járó issue hozzánk lett rendelve, első dolgunk, hogy a `develop` branch-ről leágaztassunk egy issue branch-et `i-{issue-id}-{rovid-leiras}` néven. Például `i-123-foobar-implementacio`.

Git flow:
``` shell
# az i- prefixet a git flow hozzáteszi a branch nevéhez
$ git flow feature start 123-foobar-implementacio
```

Git:
``` shell
$ git checkout develop
$ git checkout -b i-123-foobar-implementacio
```

Ezután dolgozzunk a feladaton, és commit-oljunk a branch-re.

Ha másokkal meg akarjuk osztani az eddigi munkánkat, akkor push-oljuk a branch-ünket:

Git flow:
``` shell
$ git flow feature publish 123-foobar-implementacio
```

Git:
``` shell
# ha az i-123-foobar-implementacio branch-en vagyunk, első alkalommal
$ git push -u origin i-123-foobar-implementacio
# később
$ git push
```

Ha elkészültünk, ismét push-oljuk a branch-ünket, majd hozzunk létre egy pull request-et githubon. Fontos, hogy a merge célpontjául a megfelelő branch-et válasszuk ki. Ebben az esetben ez a `develop`.

Ha a review során még módosításokra lesz szükség, commit-oljuk és push-oljuk őket.

Ha a pull request merge-ölésre került, akkor töröljük a branch-et.

[branching-modell]: https://github.com/Pepita73/webproghu_dev/wiki/Branching-modell
[git-flow]: https://github.com/petervanderdoes/gitflow-avh