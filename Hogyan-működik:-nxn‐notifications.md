# NXN Notifications

Moduláris, konfigurálható in-game értesítési rendszer FiveM RP szerverekhez. Lua-alapú logika, NUI renderelés, teljes export API — más resource-okból azonnal használható.

---

## Tartalom

- [Telepítés](#telepítés)
- [Fájlstruktúra](#fájlstruktúra)
- [Konfiguráció](#konfiguráció)
- [Színek](#színek)
- [Értesítés típusok](#értesítés-típusok)
- [Client Exportok](#client-exportok)
- [Server Exportok](#server-exportok)
- [Esemény-alapú hívás](#esemény-alapú-hívás)
- [Kódpéldák](#kódpéldák)
- [Bevált minták](#bevált-minták)

---

## Telepítés

1. Másold az `nxn-notifications` mappát a szerver `resources/` könyvtárába.
2. Add hozzá a `server.cfg`-hez — más resource-ok **elé**:

```cfg
# Más resource-ok ELŐTT töltsd be
ensure nxn-notifications
```

> ⚠️ Az `nxn-notifications`-t minden más resource elé érdemes betölteni, hogy az exportok elérhetők legyenek induláskor.

---

## Fájlstruktúra

Kizárólag a **`config.lua`** fájlt szerkeszd. A többi fájlt ne módosítsd, hacsak nem szeretnéd bővíteni a rendszert.

---

## Konfiguráció

A `config.lua` tartalmaz minden testreszabható értéket:

```lua
Config.Stack = {
  maxVisible = 5,     -- Egyszerre látható max notifikáció
  maxQueue   = 20,    -- Queue mérete
  direction  = "down" -- "down" | "up"
}

Config.Position = {
  stack   = "top-right",     -- "top-right"|"top-left"|"bottom-right"|"bottom-left"
  prompt  = "bottom-center", -- "bottom-center"|"bottom-left"|"bottom-right"
  offsetX = 32,
  offsetY = 96
}

Config.Timing = {
  defaultDuration = 5000, -- ms (0 = végtelen)
  animateIn       = 350,
  animateOut      = 300
}

Config.Animation = {
  enterStyle = "slide-fade", -- "slide-fade"|"slide"|"fade"|"scale"
  exitStyle  = "slide-fade",
  errorShake = true
}
```

---

## Színek

A `color` paraméterben megadhatsz előre definiált kulcsszót vagy tetszőleges hex kódot:

| Kulcsszó | Leírás |
|---|---|
| `"primary"` | Elsődleges (alapértelmezett) szín |
| `"success"` | Zöld — sikeres művelet |
| `"warning"` | Sárga — figyelmeztetés |
| `"error"` | Piros — hiba |
| `"white"` | Fehér |
| `"#rrggbb"` | Bármilyen egyedi hex szín |

```lua
-- Kulcsszó
exports['nxn-notifications']:ShowSimple({ color = "success" })

-- Hex
exports['nxn-notifications']:ShowSimple({ color = "#00aaff" })
```

---

## Értesítés típusok

Az 5 elérhető típus:

| Típus | Export neve | Leírás |
|---|---|---|
| **Simple** | `ShowSimple` | Egyszerű szöveges értesítés |
| **Status** | `ShowStatus` | Progress bar-os állapot (pl. hunger, thirst) |
| **Interaction** | `ShowInteraction` | Játékos-interakciós panel progresssel |
| **Discovery** | `ShowDiscovery` | Helyszín felfedezés, háttérképpel |
| **Prompt** | `ShowPrompt` | Billentyű-prompt (pl. zóna interakció) |

---

## Client Exportok

Kliens oldalról (`client.lua`-ból) hívható exportok.

### `ShowSimple`

Egyszerű, egysoros szöveges értesítés.

| Paraméter | Típus | Leírás | Default |
|---|---|---|---|
| `title` *(kötelező)* | string | Fő szöveg (nagybetűsítve jelenik meg) | — |
| `icon` | string | Material Symbol ikon neve | `"notifications"` |
| `category` | string | Kis fejléc szöveg | `""` |
| `color` | string | Szín kulcsszó vagy hex | `"primary"` |
| `duration` | number | Megjelenési idő ms-ban (0 = végtelen) | `4000` |
| `id` | string | Egyedi ID (auto-generált ha nincs megadva) | auto |
| `shake` | boolean | Shake animáció megjelenéskor | `false` |

```lua
local id = exports['nxn-notifications']:ShowSimple({
  title    = "Jármű lezárva",
  icon     = "lock",
  category = "Vehicle System",
  color    = "primary",
  duration = 4000,
})
```

---

### `ShowStatus`

Progress bar-os státusz értesítés (pl. éhség, szomjúság).

| Paraméter | Típus | Leírás | Default |
|---|---|---|---|
| `title` *(kötelező)* | string | Fő szöveg | — |
| `value` *(kötelező)* | number | Progress érték (0–100) | — |
| `icon` | string | Material Symbol ikon | `"monitor_heart"` |
| `category` | string | Fejléc szöveg | `"Bio-Stats"` |
| `subtext` | string | Kis kiegészítő szöveg a bar alatt | `""` |
| `color` | string | Accent szín | `"error"` |
| `duration` | number | Megjelenési idő ms-ban | `5000` |

```lua
exports['nxn-notifications']:ShowStatus({
  title    = "Hunger: 25%",
  icon     = "fastfood",
  category = "Bio-Stats",
  value    = 25,
  subtext  = "Immediate Nutrients Required",
  color    = "error",
})
```

> 💡 Ajánlott `duration = 0`-val (végtelen) használni, és `Dismiss()`-szel manuálisan zárni. Az `Update()`-tel frissíthető a progress.

---

### `ShowInteraction`

Játékos-interakciós panel, progress bar-ral. Érdemes `duration = 0`-val és manuális `Dismiss()`-szel kezelni.

| Paraméter | Típus | Leírás | Default |
|---|---|---|---|
| `name` *(kötelező)* | string | Játékos neve | — |
| `message` *(kötelező)* | string | Interakció szöveg (dőlttel jelenik meg) | — |
| `playerId` | number | Server ID megjelenítése | `nil` |
| `progress` | number | Progress bar értéke (0–100) | `0` |
| `icon` | string | Avatar ikon | `"person_search"` |
| `category` | string | Fejléc | `"Interaction"` |
| `color` | string | Accent szín | `"white"` |
| `duration` | number | 0 = végtelen | `0` |

```lua
local id = exports['nxn-notifications']:ShowInteraction({
  name      = "John Doe",
  playerId  = 42,
  message   = "Átkutatja a személyedet...",
  progress  = 0,
})

-- Progress frissítése közben
exports['nxn-notifications']:Update(id, { progress = 60 })

-- Befejezés után elrejtés
exports['nxn-notifications']:Dismiss(id)
```

---

### `ShowDiscovery`

Helyszín/terület felfedezés értesítő, háttérképpel és meta adatokkal.

| Paraméter | Típus | Leírás | Default |
|---|---|---|---|
| `title` *(kötelező)* | string | Helyszín neve | — |
| `tag` | string | Kis fejléc (pl. `"New Sector"`) | `"New Sector"` |
| `imageUrl` | string | Háttérkép URL (NUI-ban elérhető) | `""` |
| `meta` | table[] | Meta infók: `{{icon, text}, ...}` | `{}` |
| `color` | string | Accent szín | `"primary"` |
| `duration` | number | Megjelenési idő ms-ban | `6000` |

```lua
exports['nxn-notifications']:ShowDiscovery({
  title    = "Mission Row",
  tag      = "New Sector",
  imageUrl = "https://...",
  meta = {
    { icon = "location_on", text = "Sector 4-B" },
    { icon = "shield",      text = "High Patrol" },
  },
  color = "primary",
})
```

---

### `ShowPrompt`

Billentyű-prompt megjelenítése (pl. interakciós zónánál). A `highlight` paraméterrel kiemelheted az objektum nevét.

| Paraméter | Típus | Leírás | Default |
|---|---|---|---|
| `text` *(kötelező)* | string | Prompt szöveg | — |
| `key` | string | Billentyű felirat | `"E"` |
| `highlight` | string | Kiemelt szöveg a végén | `""` |
| `color` | string | Billentyű gomb színe | `"primary"` |
| `duration` | number | 0 = végtelen | `0` |

```lua
local promptId = exports['nxn-notifications']:ShowPrompt({
  key       = "E",
  text      = "Interact with",
  highlight = "ATM",
  color     = "primary",
})

-- Elrejtés ha elmegy a közelből
exports['nxn-notifications']:Dismiss(promptId)
```

---

### Dismiss / DismissAll / Update

```lua
-- Egy elrejtése
exports['nxn-notifications']:Dismiss(id)

-- Összes elrejtése
exports['nxn-notifications']:DismissAll()

-- Frissítés (csak a megadott mezők változnak)
exports['nxn-notifications']:Update(id, {
  title    = "Hunger: 10%",
  value    = 10,
  color    = "error",
  progress = 75,   -- interaction típusnál
  message  = "Kész...", -- interaction típusnál
})
```

---

## Server Exportok

Szerver oldalról (`server.lua`-ból) hívható exportok. A `source` a játékos szerver ID-ja. A `Broadcast*` exportok **összes** online játékosnak küldenek.

| Szerver export | Leírás |
|---|---|
| `SendSimple(src, opts)` | Simple küldése egy játékosnak |
| `SendStatus(src, opts)` | Status küldése egy játékosnak |
| `SendInteraction(src, opts)` | Interaction küldése |
| `SendDiscovery(src, opts)` | Discovery küldése |
| `SendPrompt(src, opts)` | Prompt küldése |
| `SendDismiss(src, id)` | Elrejtés egy játékosnál |
| `SendDismissAll(src)` | Összes elrejtése egy játékosnál |
| `SendUpdate(src, id, opts)` | Frissítés egy játékosnál |
| `BroadcastSimple(opts)` | Simple küldése mindenkinek |
| `BroadcastStatus(opts)` | Status küldése mindenkinek |
| `BroadcastDiscovery(opts)` | Discovery küldése mindenkinek |

```lua
-- Egy játékosnak
exports['nxn-notifications']:SendSimple(source, {
  title = "Figyelmeztetés",
  icon  = "warning",
  color = "warning",
})

exports['nxn-notifications']:SendStatus(source, {
  title = "HP: 45%",
  value = 45,
  icon  = "favorite",
  color = "error",
})

exports['nxn-notifications']:SendDismiss(source, notifId)
exports['nxn-notifications']:SendDismissAll(source)

-- Összes játékosnak (broadcast)
exports['nxn-notifications']:BroadcastSimple({
  title    = "Szerver újraindul 5 perc múlva",
  icon     = "schedule",
  color    = "warning",
  duration = 10000,
})
```

---

## Esemény-alapú hívás

Ha nem szeretnéd az export szintaxist, `TriggerEvent`-tel is hívhatod a rendszert (csak kliens oldalon).

> ⚠️ A `type` mező kötelező esemény-alapú hívásnál!

```lua
-- Megjelenítés
TriggerEvent('nxn:notify', {
  type  = "simple",
  title = "Hello világ",
  icon  = "waving_hand",
  color = "success",
})

TriggerEvent('nxn:notify', {
  type  = "status",
  title = "Thirst: 60%",
  value = 60,
  icon  = "water_drop",
})

-- Elrejtés
TriggerEvent('nxn:dismiss', id)
TriggerEvent('nxn:dismissAll')

-- Frissítés
TriggerEvent('nxn:update', id, { value = 30, title = "Thirst: 30%" })
```

---

## Kódpéldák

### Hunger/Thirst rendszer integráció

```lua
local hungerNotifId = nil

local function UpdateHunger(value)
  if value < 30 then
    if hungerNotifId then
      -- Már látható, csak frissítjük
      exports['nxn-notifications']:Update(hungerNotifId, {
        title = "Hunger: " .. value .. "%",
        value = value,
      })
    else
      -- Első megjelenítés
      hungerNotifId = exports['nxn-notifications']:ShowStatus({
        title    = "Hunger: " .. value .. "%",
        icon     = "fastfood",
        category = "Bio-Stats",
        value    = value,
        subtext  = "Immediate Nutrients Required",
        color    = "error",
        duration = 0, -- végtelen
      })
    end
  elseif hungerNotifId then
    exports['nxn-notifications']:Dismiss(hungerNotifId)
    hungerNotifId = nil
  end
end
```

### Átmotozás / cuff interakció

```lua
local function StartSearch(targetName, targetId)
  local id = exports['nxn-notifications']:ShowInteraction({
    name      = targetName,
    playerId  = targetId,
    message   = "Átkutatja a személyedet...",
    progress  = 0,
  })

  local duration = 5000
  local steps    = 20
  local interval = duration / steps

  CreateThread(function()
    for i = 1, steps do
      Wait(interval)
      exports['nxn-notifications']:Update(id, {
        progress = (i / steps) * 100
      })
    end
    exports['nxn-notifications']:Dismiss(id)
  end)
end
```

---

## Bevált minták

- **Végtelen notifikáció kezelése:** mindig tárold el a visszakapott ID-t, és hívj `Dismiss(id)`-t, ha már nem szükséges. Ne támaszkodj `DismissAll()`-ra, mert az más resource notifikációit is eltünteti.

- **Queue limit:** ha sokat hívsz egymás után, a `maxQueue` limit felett az újabb notifikációk eldobódnak. Kritikus értesítéseknél adj egyedi `id`-t és használj `Update()`-t.

- **Prompt + zóna:** a `ShowPrompt`-ot `Enter zone` eseménynél jelenítsd meg, és `Exit zone`-nál hívj `Dismiss(promptId)`-t. A `promptId`-t globálisan tárold a scriptedben.