## Az ötlet
Munkahelyi feladatból indult az ötlet. Több feladat kapcsán már két nyelven is implementáltam feladatspecifikus megoldást ilyen példára. Az ötlet az volt, hogy továbbfejlesztem és általánosítom a már meglévő megoldási elvet.
A feladatspecifikus megoldás csak az adott, pontosan definiált részeket válogatta ki egy szöveges állományból. A továbbfejlesztés és általánosítás azt jelenti, hogy előre meghatározott parancsokkal és azok argumentumaival tetszőleges állomány tetszőleges (lehetséges) kiválasztható részleteit lehet kiválogatni.
A fejlesztés kezdetén körvonalazódtak a következő funkciók.
* A szöveg hátralevő részében keresés case sensitive, case insensitive kereséssel vagy regex kódokkal
* A fenti módon megtalált pozíció relatív eltolásának lehetősége
* A kiválasztandó szakaszt egy kezdet és egy vég írja le a fenti módon
* Egy csak kezdet alkalmazása a szövegben egy pozíció eltolást (üres menetet) jelent, eredmény kiírása nélkül
* A szakasz keresési eljárását lehet többszörözni darabszámmal vagy végfeltétellel
* A megtalált szakaszok a kimenetre kerülnek
* A többszörözésen belül köbb egymás utáni kiválasztás is lehetséges. Ez a két szint létezik. Többszörözés nélküli szekvencia üres menettel és / vagy kiválasztásokkal vagy egy többszöröző keretbe foglalt hasonló szekvencia többszörözve. 
* Tetszés szerint egyes szakaszt vagy a teljes többszörözött ciklust adatszerkezetbe (tömb) is lehet íratni, a abból egyes, jól körülírható adatok további feldolgozásra kerülnek.
* Kiegészítő jelleggel egy soremelést is be lehet illeszteni egy paranccsal, ami által s kimenet jobban formázhatóvá válik.

## A fő funkciók
A megvalósítás Powershell-ben történt. Itt könnyen megoldható, hogy az adott kód önálló programként fut, esetleg egy külső kódból modulként meghívható.
A három fő funkcionális egység a következő.
* Az átadott parancssztring beolvasása egy adatszerkezetbe és közben alapvető szintaktikai ellenőrzés. Az előírt argumentumok meglétét vizsgálja és típusát, ahol lehetséges és / vagy értelmes.
* A következő egység az adatszerkezetből beparzolja az utasításokat egy másik, a végrehajtást szem előtt tartó adatszerkezetbe, ahol a ciklusok már egymásba vannak ágyazva.
* A harmadik eljárás a második szakaszban elkészült több szintű adatszerkezetet olvassa be és ennek során kiválogatja a szövegből a parancsokkal definiált szakaszokat







|    | 1 | 2   | 3 | 4  | 5 | 6   | 7 | 8 | 9   | 10 | 11 | 12 | 13 | 14  | 15 | 16 | 17 | 18 | 19  | 20 | 21 | 22 | 23 |
| -- | - | --- | - | -- | - | --- | - | - | --- | -- | -- | -- | -- | --- | -- | -- | -- | -- | --- | -- | -- | -- | -- |
| 0  | b |     |   | ou |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 1  |   | icg | r |    |   |     |   |   |     |    |    |    |    |     |    |    |    |    |     |    |    |    |    |
| 2  |   |     | r |    |   |     |   |   |     |    | e  |    |    |     |    |    |    |    |     |    |    |    |    |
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
