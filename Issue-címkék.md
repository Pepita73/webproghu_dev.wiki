# Tartalomjegyzék

- [Fontossági sorrend][toc-priority]
- [Állapot][toc-status]
- [Típus][toc-type]
- [Érintett terület][toc-scope]
- [Jelölők][toc-tag]

# Fontossági sorrend címkék [PN: *]
[toc-priority]: #fontoss%C3%A1gi-sorrend-c%C3%ADmk%C3%A9k-pn-

Egy issuen egyszerre csak egy fontossági sorrend címke szerepelhet.

- "**P1: critical**": Mielőbbi megoldást igénylő feladatok. Főleg productiont érintő, ott leállást, fontos funkció kiesést, stb. okozó problémáknak.

- "**P2: high**": A következő milestone-hoz szükséges feladatok.

- "**P3: normal**": Alap prioritás; jó lenne ha elkészülne, de akár csúszhat a következő milestone-ba is.

- "**P4: low**": Valid igény, probléma, de kevés embert érint, van rá workaround, stb. A brainstorming jellegű issuek is ezt kapják. Ha érkezik PR, akkor ha időnk engedi, merge-ölhetjük.

# Állapot címkék [Status: *]
[toc-status]: #%C3%81llapot-c%C3%ADmk%C3%A9k-status-

Egy issuen egyszerre csak egy állapot címke szerepelhet.

- "**Status: new**": Frissen beküldött issue; lehet, hogy nincs elég infó róla; be kell sorolni, el kell dönteni, hogy tényleges feladat-e, kell-e rajta dolgozni. Ha nem tudod, hova kerüljön egy új issue, tedd rá csak ezt a címkét.

- "**Status: confirmed**": Tényleges issue, ha megvan a kellő információ, lehet dolgozni rajta.

- "**Status: active**": Valaki elkezdett dolgozni rajta, elkészült a branch, vagy dokumentáció esetén esetleg a megfelelő wiki oldal/szekció valami *lorem ipsum* szöveggel (a branchet/wikit érdemes szerkesztéssel vagy commentben megemlíteni/linkelni).

- "**Status: needs review**": A felelősök úgy vélik, hogy kész a megoldás; van PR hozzá, vagy kész a dokumentáció; valakinek ellenőriznie kell.

- "**Status: fixed**": A PR be lett merge-ölve a megfelelő helyre, vagy a dokumentáció megfelelő; be lehet zárni.

- "**Status: blocked**": A folytatásához meg kell oldani egy másik issuet. A függőséget célszerű beleszerkeszteni az eredeti kiírásba.

- "**Status: invalid**": Téves vagy elavult bejelentés; nem kell foglalkozni vele, be lehet zárni.

- "**Status: wontfix**": Egyelőre nem foglalkozunk vele; túl kis jelentőségű túl nagy ráfordítás igénnyel vagy "out of scope"; be lehet zárni.

- "**Status: works as intended**": Ez feature, nem pedig bug :) be lehet zárni.

- "**Status: duplicate**": Erre már létezik issue, amit linkelni kell. Ezt az issuet be kell zárni, és a további munkát, megbeszélést a linkelt issueban kell folytatni.

A mindenkor [aktuális lista itt][labels-status] érhető el.

# Típus címkék [Type: *]
[toc-type]: #t%C3%ADpus-c%C3%ADmk%C3%A9k-type-

Egy issuen egyszerre csak egy típus címke szerepelhet. Kivételt képez a "**Type: tracking**", amit több kisebb feladatból álló issuekon kell elhelyezni az alap típusával együtt (vagy ha ez nem egyértelműen meghatározható, akkor szerepelhet önmagában is).

- "**Type: bug**": Valami nem, vagy nem megfelőlen működik.

- "**Type: enhancement**": Új feature vagy egy meglévő javítása.

- "**Type: deprecation**": Kommunikálni kell, hogy egy feature megszűnik.

- "**Type: removal**": Egy feature tényleges eltávolításra kerül.

- "**Type: maintenance**": Mindenféle karbantartási feladathoz, pl. refaktorálás, segítő szkriptek írása, stb.

- "**Type: discuss**": Valamit meg kell beszélni, vagy dönteni kell valamiről. Azok az issuek, amik csak (a projektre általánosságban vonatkozó) kérdéseket tartalmaznak, szintén ezt a címkét kapják.

- "**Type: tracking**": Egy nagyobb feladatot követő issue. A tényleges munkát szét kell osztani kisebb issuekra, ebben pedig felvenni őket taskként. Egy ilyen issue egy saját branchet indít `develop`-ról. A részfeladatokat általában ebből a branchből kell indítani, és ide kell merge-ölni őket `develop` helyett. Ha az összes részfeladat elkészült, akkor lehet ennek az issuenak a branchét merge-ölni `develop`-ba.

A mindenkor [aktuális lista itt][labels-type] érhető el.

# Érintett terület címkék [Scope: *]
[toc-scope]: #%C3%89rintett-ter%C3%BClet-c%C3%ADmk%C3%A9k-scope-

Egy issue több területet is érinthet, így ezekből szükség esetén több is szerepelhet egy issuen. Minél több ilyen címke szükséges egy issuera, annál valószínább, hogy a típusa *tracking*.

- "**Scope: documentation**": Valamit dokumentálni kell, vagy a dokumentáción javítani.

- "**Scope: test**": Tesztekkel kapcsolatos feladat.

- "**Scope: backend**": Backend feladat.

- "**Scope: frontend**": Frontend feladat.

- "**Scope: dev env**": A fejlesztői környezetre vonatkozó feladat.

- "**Scope: build**": Build szkriptekre, deploy megoldásokra vonatkozó feladat.

- "**Scope: security**": Biztonsággal kapcsolatos feladat.

- "**Scope: meta**": A projekttel és menedzselésével kapcsolatos issue.

- "**Scope: hosting**": A tárhellyel kapcsolatos issue.

A mindenkor [aktuális lista itt][labels-scope] érhető el.

# Jelölő címkék [Tag: \*]
[toc-tag]: #jel%C3%B6l%C5%91-c%C3%ADmk%C3%A9k-tag-

Ezekből a címkékből tetszőleges számú alkalmazható egy issuera, ha igaz rá a címke leírása.

- "**Tag: question**": Valami nem tiszta az issueval kapcsolatban, nem vagy csak részben lehet haladni vele. Ha megvan a szükséges infó, vegye le róla a kérdező vagy a felelős.

- "**Tag: help wanted**": Elakadtunk az issue megoldásával, vagy jelenleg mégsem tudunk foglalkozni vele. Ha elhárult a probléma, vagy van új felelős, vegyük le róla.

- "**Tag: doc needed**": Dokumentálandó infó van az issueban. Létre kell hozni hozzá egy új, "**Scope: documentation**" issuet, amiben hivatkozni kell erre az issuera. A dokumentáció írást célszerű akkor megtenni, amikor ez az issue már *fixed* állapotban van. Ha elkészült a dokumentáció, ezt a címkét le kell cserélni *documented*-re.

- "**Tag: documented**": Az elkészült dokumentációt linkelni kell, és a "**Tag: doc needed**" címkét le lehet venni.

- "**Tag: good first issue**": Egyszerű probléma, kis előismerettel vagy segítséggel megoldható.

A mindenkor [aktuális lista itt][labels-tag] érhető el.

[labels-status]: https://github.com/Pepita73/webproghu_dev/labels?utf8=%E2%9C%93&q=Status%3A
[labels-type]: https://github.com/Pepita73/webproghu_dev/labels?utf8=%E2%9C%93&q=Type%3A
[labels-scope]: https://github.com/Pepita73/webproghu_dev/labels?utf8=%E2%9C%93&q=Scope%3A
[labels-tag]: https://github.com/Pepita73/webproghu_dev/labels?utf8=%E2%9C%93&q=Tag%3A

---

Vonatkozó issue(k):

- [#19 - Issue címkék](https://github.com/Pepita73/webproghu_dev/issues/19)
- [#23 - Issue címkék dokumentálása](https://github.com/Pepita73/webproghu_dev/issues/23)