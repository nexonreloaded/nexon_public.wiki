
# 🚗 Car Spawn Script – Dokumentáció

Ez a script egy FiveM kiegészítő, amely lehetővé teszi a jogosult játékosok számára, hogy parancson keresztül járműveket hívjanak le, illetve töröljék azokat. A notifikációk az `nxn-notifications` export segítségével jelennek meg.

---

## Parancsok

| Parancs | Szintaxis | Leírás |
|---|---|---|
| `/car` | `/car [modellnév]` | Lehív egy járművet a megadott modell alapján |
| `/delcar` | `/delcar` | Törli a játékos jelenlegi járművét |

---

## `/car` – Jármű lehívása

### Leírás
A `/car` parancs segítségével a játékos egy adott GTA modellnevű járművet tud spawnolni maga elé. Ha nem ad meg modellnevet, az alapértelmezett jármű az `adder`.

### Szintaxis
```
/car [modellnév]
```

### Működési folyamat

1. **Parancs regisztrálása** – A `RegisterCommand('car', ...)` hívással a script regisztrálja a parancsot az erőforrás indulásakor.
2. **Modell validáció** – Az `IsModelValid()` függvénnyel ellenőrzi, hogy a megadott modellnév létezik-e a játékban. Ha érvénytelen, hibaértesítést küld és megszakítja a végrehajtást.
3. **Modell betöltése** – A `RequestModel()` és `HasModelLoaded()` függvényekkel betölti a modellt. Ha 10 másodpercen belül (20 × 500ms) nem töltődik be, hibaüzenetet dob.
4. **Jogosultság ellenőrzése** – Az `IsPlayerAceAllowed()` hívással ellenőrzi, hogy a játékosnak megvan-e a `car.spawn` ACE joga. Ha nincs, hibaértesítést küld.
5. **Jármű spawnolása** – A `CreateVehicle()` segítségével a jármű a játékos aktuális koordinátáin és irányában jön létre.
6. **Konfiguráció** – A rendszám `"ADMIN"`-ra van állítva (`SetVehicleNumberPlateText`), majd a játékos automatikusan beül a járműbe (`SetPedIntoVehicle`).
7. **Értesítés** – Sikeres spawn esetén egy zöld `success` értesítés jelenik meg az `nxn-notifications` exporton keresztül.

### Hibaesetek

| Hiba | Leírás | Értesítés színe |
|---|---|---|
| Érvénytelen modell | A megadott modell nem létezik a játékban | 🔴 `error` |
| Betöltési timeout | A modell 10 mp alatt nem töltődött be | 🔴 `error` |
| Nincs jogosultság | A játékosnak hiányzik a `car.spawn` ACE jog | 🔴 `error` |

---

## `/delcar` – Jármű törlése

### Leírás
A `/delcar` parancs törli azt a járművet, amelyben a játékos éppen ül. Kizárólag a legutolsó, aktuálisan használt jármű kerül törlésre.

### Szintaxis
```
/delcar
```

### Működési folyamat

1. **Jármű lekérése** – A `GetVehiclePedIsIn()` segítségével lekéri a játékos jelenlegi járművét.
2. **Törlés** – Ha a játékos járműben ül (`vehicle ~= 0`), a `DeleteVehicle()` törli azt.
3. **Jogosultság ellenőrzése** – Az `IsPlayerAceAllowed()` hívással ellenőrzi a `car.delete` ACE jogot. Ha hiányzik, hibaértesítést küld.
4. **Értesítés** – Sikeres törlés esetén zöld `success` értesítés jelenik meg.

### Hibaesetek

| Hiba | Leírás | Értesítés színe |
|---|---|---|
| Nincs jogosultság | A játékosnak hiányzik a `car.delete` ACE jog | 🔴 `error` |

> ⚠️ **Megjegyzés:** A jelenlegi implementációban a jármű törlése a jogosultság-ellenőrzés **előtt** történik meg. Ez azt jelenti, hogy jogosulatlan játékos is törölheti a járművét, majd csak utána kap hibaüzenetet. Érdemes a sorrendet megfordítani.

---

## Függőségek

| Erőforrás | Szerep |
|---|---|
| `nxn-notifications` | In-game értesítések megjelenítése (export: `ShowSimple`) |

---

## ACE Jogosultságok

A script az alábbi ACE jogokat használja az `server.cfg`-ben konfigurálható módon:

```
add_ace group.admin car.spawn allow
add_ace group.admin car.delete allow
```

| ACE jog | Parancs | Leírás |
|---|---|---|
| `car.spawn` | `/car` | Jármű lehívásának engedélyezése |
| `car.delete` | `/delcar` | Jármű törlésének engedélyezése |

---

## Ismert problémák / Javítási javaslatok

- **`/delcar` jogosultság-sorrend:** A törlés a jog-ellenőrzés előtt fut le – a sorrendet meg kell fordítani.
- **`IsPlayerAceAllowed(playerPed(), ...)`:** A `playerPed()` hívás hibás, mivel a `PlayerPedId()` nem függvényként hívandó itt – `playerPed` (zárójelek nélkül) a helyes.
- **Modell memóriából való eltávolítása:** A `SetModelAsNoLongerNeeded()` hívás hiányzik a modell betöltése után, ami memóriaszivárgást okozhat.

