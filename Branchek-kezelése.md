# Alapok

Az alapvető struktúra leírása a [Branching modell][branching-modell] oldalon található. Ez az oldal a leggyakoribb esetekre vonatkozó példák gyűjtőhelye, szükség esetén nyugodtan bővíthető.

A példák tiszta working directoryra vonatkoznak, a különböző összeütközések megoldását itt egyelőre nem részletezzük.

# git és git flow

Mivel a "successful" branching modellt próbáljuk követni, a branchek kezelésének megkönnyítésére használható a [git flow][git-flow] nevű git "extension" gyűjtemény is. A telepítésére vonatkozó információk a projekt wikijében találhatóak. Ugyanakkor a branchek kezelése a hagyományos git parancsokkal is megoldható.

A git flow megfelelő beállítását (fő branch nevek és prefixek) elvégzi a `git clone` után futtatandó `scripts/git-flow-setup.sh` script.

# Hagyományos feladatok megoldása

Ha egy fejlesztéssel járó issue hozzánk lett rendelve, első dolgunk, hogy a `develop` branchről leágaztassunk egy issue branchet `i-{issue-id}-{rovid-leiras}` néven. Például `i-123-foobar-implementacio`.

Git flow:
``` shell
# az i- prefixet a git flow hozzáteszi a branch nevéhez
$ git flow featuer start 123-foobar-implementacio
```

Git:
``` shell
$ git checkout develop
$ git checkout -b i-123-foobar-implementacio
```

Ezután dolgozzunk a feladaton, és commitoljunk a branchre.

Ha másokkal meg akarjuk osztani az eddigi munkánkat, akkor pusholjuk a branchünket:

Git flow:
``` shell
$ git flow feature publish 123-foobar-implementacio
```

Git:
``` shell
# ha az i-123-foobar-implementacio branchen vagyunk, első alkalommal
$ git push -u origin i-123-foobar-implementacio
# később
$ git push
```

Ha elkészültünk, ismét pusholjuk a branchünket, majd hozzunk létre egy pull requestet githubon. Fontos, hogy a merge célpontjául a megfelelő branchet válasszuk ki. Ebben az esetben ez a `develop`.

Ha a review során még módosításokra lesz szükség, commitoljuk és pusholjuk őket.

Ha a pull request merge-ölésre került, akkor töröljük a branchet.

[branching-modell]: https://github.com/Pepita73/webproghu_dev/wiki/Branching-modell
[git-flow]: https://github.com/petervanderdoes/gitflow-avh