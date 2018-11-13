# KSZKépzés rework (megbeszélés):

**Bárki számára elérhető funkciók:**
* Főoldal modernebbé alakítása, tartalommal bővítése, a diabemutató továbbfejlesztése: lapozása lehetőség
* Menü átformálása, modernizálása
* Köreink bemutatása menüpont átformálása: Egy almenü létrehozása, ahol kiválaszthatja a felhasználó, hogy melyik körről szeretne olvasni
* Képzők bemutatása (bemutatkozást a képzőktől kérünk)
* Hírek újraírása (többnyire a megjelenés, stílus átírása)
* Admin jogok kezelése (back-endről lekérjük a felhasználó privilégiumát, majd ez alapján döntünk front-end szinten, hogy mit jelenítsünk meg)
* Bárki számára nem érhető el az Admin tartalom (Error 403 - forbidden dobása, ha nem jogosult felhasználó kéri le az oldalt)

**Csak admin és képző jogú felhasználók számára elérhető funkciók:**
* Statisztika (jelenlét számontartása, a jelenlévőkről szövegek információk tárolása, akár minden alkalomhoz külön)
* A házi feladatok oldalnak egy adminok számára készült oldala (képződő kiválasztása után látja a feltöltött feladatokat, majd a házi feladat osztályozását tudja megtenni)

**Regisztráció, bejelentkezés:**
* Ezek a funkciók az auth.sch segítségével lesznek megvalósítva
* A képzés előtt a hírekben és a főoldalon meghírdetésre kerül a regisztrációs időszak
* A regisztrációs időszakban érvényes auth.sch accounttal rendelkező felhasználók regisztrálhatnak a képzésre
* A regisztrációs időszak után csak érvényes regisztrációval rendelkezők tudnak bejelentkezni
* A többi felhasználó tájékoztatása a regisztrációs időszak lejáratáról, további regisztráció nem lehetséges az adott képzés időszakában a következő képzésig

**Funkciók, amelyek a bejelentkezés után érhetők el:**
* Mindenkinek megjelenik egy saját profil ablak, információkat a bejelentkezett felhasználóról (név, becenév, profilkép, szobaszám (vagy külsős), e-mail cím)
* A profil ablakban elérhető funkciók: adatmódosítás (pl.: jelszóváltoztatás), profilkép feltöltés stb.
* Házi feladat oldal: itt lehet leadni a feladatokat, illetve itt lehet megtekinteni a beadottakat. Ez az oldal más a képzőknek és a képződőknek. A képződő az adott feladat kíválasztása után egy felugró ablakban tekintheti meg a feladat részleteit: feladat leírása, fájlkiválasztó, korábbi feltöltések,  kommentek az előző feltöltésekről, javító megnevezése stb. 

**További követelmények (a lista menet közben bővülhet):**
* Hatékonyabb mobileszköz-támogatás
* Backend további fejlesztése a követelmények mentén
