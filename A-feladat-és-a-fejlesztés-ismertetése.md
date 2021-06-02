## Az ötlet
Munkahelyi feladatból indult az ötlet. Több feladat kapcsán már két nyelven is implementáltam hasonló, de nem általános, hanem szigorúan feladatspecifikus megoldást. Az ötlet az volt, hogy továbbfejlesztem és általánosítom a már meglévő megoldási elvet.
A feladatspecifikus megoldás csak az adott, pontosan definiált részeket válogatta ki egy szöveges állományból. A továbbfejlesztés és általánosítás azt jelenti, hogy előre meghatározott parancsokkal és azok argumentumaival tetszőleges állomány tetszőleges (lehetséges) kiválasztható részleteit lehet kiválogatni.
A fejlesztés kezdetén körvonalazódtak a következő funkciók.
* A szöveg hátralevő részében keresés case sensitive, case insensitive kereséssel vagy regex kódokkal.
* A fenti módon megtalált pozíció relatív eltolásának lehetősége.
* A kiválasztandó szakaszt egy kezdet és egy vég írja le a fenti módon.
* Egy csak kezdet alkalmazása (vége nélkül) a szövegben egy pozíció eltolást (üres menetet) jelent, eredmény kiírása nélkül.
* A szakasz keresési eljárását lehet többszörözni darabszámmal vagy végfeltétellel.
* A megtalált szakaszok a kimenetre (egy változóba) kerülnek.
* A többszörözésen belül több egymás utáni kiválasztás is lehetséges. Két kiválasztási és vezérlési szint létezik. Többszörözés nélküli szekvencia üres menettel és / vagy kiválasztásokkal vagy egy többszöröző keretbe foglalt hasonló szekvencia többszörözve. 
* Tetszés szerint egyes szakaszt vagy a teljes többszörözött ciklust adatszerkezetbe (tömb) is lehet íratni további feldolgozás céljára.
* Kiegészítő jelleggel egy soremelést is be lehet illeszteni egy paranccsal, ami által a kimenet jobban formázhatóvá válik.

## A fő funkciók
A megvalósítás Powershell-ben történt. Itt könnyen megoldható, hogy az adott kód önálló programként fut, esetleg egy másik kódból modulként meghívható.
A három fő funkcionális egység a következő.
* Az átadott parancssztring beolvasása egy adatszerkezetbe és közben alapvető szintaktikai ellenőrzés. Ez az előírt argumentumok meglétét vizsgálja és típusát, ahol lehetséges és / vagy értelmes.
* A következő egység az adatszerkezetből beparzolja az utasításokat egy másik, a végrehajtást is vezérlő adatszerkezetbe, ahol a vezérlési szerkezet szintjei is le van képezve.
* A harmadik eljárás a második szakaszban elkészült több szintű adatszerkezetet olvassa be. ennek során kiválogatja a szövegből a parancsokkal definiált szakaszokat és az előírtakat a egyszerű kimenet mellett a parancsban megadott nevű tömbhöz is hozzáadja.   
### A parancsok a következők:
* b = szakasz kezdete
* e = szakasz vége
* i = case insens. keresés stringre
* c = case sens. keresés stringre
* g = keresés regex kóddal
* r = a találat kezdetének rel. pozíciója az (i|c|g)-ben megadott pozícióhoz képest
* o = darabszámmal megadott többszörözés kezdete 
* t = darabszámmal megadott többszörözés darabszáma
* u = végfeltétellel megadott többszörözés kezdete
* x = végfeltétellel megadott többszörözés végfeltétele
* s = a megelőző kinyert tartalom adatszerkezetbe írása
* n = soremelés beszúrása
* f = parancsok vége jel  
Az egyes parancsok argumentumai:
* b = ''
* e = ''
* i = 'string'
* c = 'string'
* g = 'string'
* r = 'int32'
* o = ''
* t = 'int32'
* u = ''
* x = 'string'
* s = 'string'
* n = ''
* f = ''  
A lehetséges vezérlési lefutásokat a Fordítóprogramok c. tárgy során elsajátított parzerek alapján egy állapotautomatában leképezett vezérléssel valósítottam meg. Mivel nyelvtan nem állt rendelkezésemre, ezért a táblázatot a lehetséges lefutások alapos átgondolásával és próbálgatással hoztam létre.
### A tablázat a következő:
|    | 1 | 2   | 3 | 4  | 5 | 6   | 7 | 8 | 9   | 10 | 11 | 12 | 13 | 14  | 15 | 16 | 17 | 18 | 19  | 20 | 21 | 22 | 23 |
| -- | - | --- | - | -- | - | --- | - | - | --- | -- | -- | -- | -- | --- | -- | -- | -- | -- | --- | -- | -- | -- | -- |
| 0  | b |     |   | ou |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 1  |   | icg | r |    |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 2  |   |     | r |    |   |     |   |   |     |    | e  |    |    |     |    |    |    | x  |     |    |    |    |    |
| 3  | b |     |   |    |   |     |   | e |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 4  |   |     |   |    | b |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 5  |   |     |   |    |   | icg | r |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 6  |   |     |   |    |   |     | r |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 7  |   |     |   |    |   |     |   |   |     |    |    |    | e  |     |    |    |    |    |     |    |    |    |    |
| 8  |   |     |   |    |   |     |   |   | icg | r  |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 9  | b |     |   | ou |   |     |   |   |     | r  | n  | s  |    |     |    |    |    |    |     |    |    |    | f  |
| 10 | b |     |   | ou |   |     |   |   |     |    | n  | s  |    |     |    |    |    |    |     |    |    |    | f  |
| 11 | b |     |   | ou |   |     |   |   |     |    |    | s  |    |     |    |    |    |    |     |    |    |    | f  |
| 12 | b |     |   | ou |   |     |   |   |     |    | n  |    |    |     |    |    |    |    |     |    |    |    | f  |
| 13 |   |     |   |    |   |     |   |   |     |    |    |    |    | icg | r  |    |    |    |     |    |    |    |    |
| 14 | b |     |   |    |   |     |   |   |     |    |    |    |    |     | r  | n  | s  | x  |     | t  |    |    |    |
| 15 | b |     |   |    |   |     |   |   |     |    |    |    |    |     |    | n  | s  |    |     |    |    |    |    |
| 16 | b |     |   |    |   |     |   |   |     |    |    |    |    |     |    |    | s  | x  |     | t  |    |    |    |
| 17 | b |     |   |    |   |     |   |   |     |    |    |    |    |     |    | n  |    | x  |     | t  |    |    |    |
| 18 |   |     |   |    |   |     |   |   |     |    |    |    |    |     |    |    |    |    | icg | r  |    |    |    |
| 19 | b |     |   | ou |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     | r  | n  | s  | f  |
| 20 | b |     |   | ou |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    | n  | s  | f  |
| 21 | b |     |   | ou |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    |    | s  | f  |
| 22 | b |     |   | ou |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    | n  |    | f  |
| 23 |   |     |   |    |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |

Ahol több jel is van egy mezőben ott nagyon hasonló lefutások történnek. Ezeket a kódban választom szét. A táblázat nagyjából 3x-osára növelésével kiküszöbölhető lenne az összes ütközés. Ettől eltekintettem. A vezérlési lefutások így is megfelelően követhetők.  
A táblázatnak mindkét koordinátája az állapotokat jelenti. Az adott állapot sorában a következő parancs betűjét a parancs hatására beálló állapot oszlopába írtam.
