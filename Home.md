# Projektplan: Weltraum-Programmierspiel (Beamer-Edition)

Ein kollaboratives Echtzeit-Weltraumspiel für den Informatikunterricht zum schrittweisen Erlernen der Programmiersprache Rust, basierend auf **SpacetimeDB v2.13**, **Dioxus 0.7 Web (Wasm)** und dem **Zed-Editor** über das Schultooling **uhlaunch**.

---

## 1. Vision & Spielkonzept

* **Die Spielwelt (Beamer):** Auf dem großen Beamer im Klassenzimmer wird ein lebendiger 2D-Weltraumsektor mit Sternenhintergrund, Asteroidenfeldern, Raumstationen und Drohnenschwärmen projiziert.
* **Onboarding (Phase 0):** Alle Schüler starten gemeinsam an einer gigantischen, neutralen **Megastation** im Zentrum des Sektors. Jeder Schüler steuert ein Start-Bauschiff manuell (Maussteuerung im Web-Dashboard), fliegt in den Sektor hinaus und errichtet dort seine eigene **Heimat-Raumstation** in seiner Spielerfarbe.
* **Der Programmier-Übergang:** Sobald die Heimatbasis errichtet ist, können dort Arbeitsschiffe und Drohnen gebaut werden. Diese Drohnen besitzen **keine Handsteuerung mehr** – sie können ausschließlich über die **Rust-Programmierschnittstelle (API)** gesteuert werden!
* **Gameplay-Loop:** Drohnen scannen Asteroiden, fliegen Ressourcen an, bauen Erz ab und transportieren es zur Heimatbasis zurück. Mit den Erzen werden Upgrades (Reichweite, Geschwindigkeit, Laderaum) und weitere Schiffe erforscht.
* **Reichweiten- & Rettungsmechanik:** Die Schiffe operieren innerhalb der Funk-Reichweite der Heimatbasis. Verlassen einfache Schiffe die Reichweite, werden sie nach einem Countdown zerstört; Schiffe höherer Stufen treiben manövrierunfähig im All und können durch eigene oder befreundete Mitschüler-Schiffe gerettet und abgeschleppt werden.
* **Zonen:** Sichere Schutzzone um Megastation und Heimatbasen; freiwilliges PvP und KI-Piraten in den tiefen Asteroidengürteln.

```mermaid
flowchart TD
    MegaStation["Zentrale Mega-Station (Start aller Schüler)"]
    BuilderShip["1. Bauschiff (Manuelle Maussteuerung)"]
    HomeBase["2. Eigene Heimatbasis (In Schülerfarbe)"]
    RustBot["3. Drohnenflotte (NUR per Rust-Code steuerbar)"]
    Asteroids["4. Asteroidengürtel (Erz, Energie, Gefahren)"]
    
    MegaStation -->|Start| BuilderShip
    BuilderShip -->|Ausbau im All| HomeBase
    HomeBase -->|Produktion| RustBot
    RustBot -->|Scannen & Abbau| Asteroids
    Asteroids -->|Ressourcen-Lieferung| HomeBase
```

---

## 2. Systemarchitektur & Komponenten

```mermaid
flowchart LR
    subgraph ServerBackend ["SpacetimeDB Server Module (v2.13)"]
        World["Tabellen (Ship, Base, Asteroid, Player)"]
        Ticker["Scheduled Reducer (2-4 Hz Tick Loop)"]
        Views["Views (Spectator vs. Player Radar)"]
    end

    subgraph ClassroomDisplay ["Beamer (Klassenzimmer)"]
        BeamerApp["Dioxus Web Canvas + Web Audio"]
    end

    subgraph StudentPC ["Schüler-Arbeitsplatz"]
        uhlaunch["uhlaunch (Launcher)"]
        Zed["Zed Editor (Rust Template)"]
        Browser["Dioxus Web Dashboard (Radar & Token)"]
    end

    ServerBackend <-->|WebSockets| BeamerApp
    ServerBackend <-->|WebSockets| Browser
    ServerBackend <-->|spacetimedb-sdk| Zed
    uhlaunch -->|Gitea Clone & Open| Zed
```

### 1. SpacetimeDB Server (`server/`)
* **SpacetimeDB Version:** 2.13 (Rust cdylib Module, neueste `spacetimedb = "2.13"`).
* **Tick-Engine:** Ein `#[spacetimedb::reducer]` wird über `ScheduleAt` alle 250–500 ms (2–4 Ticks/s) aufgerufen:
  * Aktualisiert Vektor-Positionen `pos += vel * dt`.
  * Verarbeitet eingereichte Aktionen (`fly_to`, `mine`, `transfer`, `dock`).
  * Prüft Signalreichweiten der Basen und verwaltet Countdowns.
  * Prüft Kollisionen und Asteroiden-Vorkommen.
* **Views:**
  * `beamer_spectator_view`: Öffentliche Gesamtsicht aller Einheiten, Stationen und Effekte.
  * `player_radar_view`: Gefilterte Sicht (`ctx.sender()`), die nur Objekte im Sensorradius der eigenen Schiffe und Stationen zurückgibt.

### 2. Beamer-Applikation (`beamer/`)
* **Framework:** Dioxus Web (Wasm) mit HTML5 2D Canvas.
* **Grafik:** Sci-Fi-Top-Down-Optik mit Partikel-Triebwerksschweifen in Teamfarben, glühenden Asteroiden, Laserstrahlen beim Abbau und Reichweitenkreisen der Basen.
* **Sound (Web Audio API):** Akustische Pings bei erfolgreichen Erzabgaben, Warnsirenen bei Piratenangriffen oder Schiffen in Seenot.
* **Scoreboard:** Live-Seitenleiste mit Ranglisten (Abgebautes Erz, Aktive Flotte, Rettungspunkte).

### 3. Schüler-Web-Dashboard (`client-web/`)
* Erlaubt den Login und zeigt den Megastations-Hangar.
* Manuelle Maussteuerung für das erste Bauschiff zum Platzieren der Basis.
* Nach Basenbau: Anzeige des persönlichen **API-Tokens** (One-Click-Copy) sowie des Status der eigenen Basis und des lokalen Radars.

### 4. Schüler-Entwicklungsumgebung & Bot-Template (`bot-template/`)
* Integriert in das bestehende Schultooling **uhlaunch**:
  * Schüler wählt in `uhlaunch` die Übung aus.
  * `uhlaunch` forkt das Template-Repo auf Gitea (`git.local.uhle.cloud`), klont es nach `/mnt/<username>/...` und öffnet es direkt im **Zed-Editor**.
* Der Schüler fügt sein Token in `config.toml` ein.
* Er programmiert die Bot-Entscheidungslogik in `src/ai.rs`.
* Start des Bots über das integrierte Terminal in Zed via `cargo run`.

---

## 3. Didaktisches Stufen- & Lehrplanmodell

Das Spiel führt Schritt für Schritt durch elementare Rust-Strukturen, ohne Schüler mit komplexen Konzepten (wie Lifetimes oder rohen Zeigern) zu überfordern.

```mermaid
flowchart TD
    S0["Stufe 0: Basenbau (Maussteuerung / Verständnis der Spielwelt)"]
    S1["Stufe 1: Einzelner Miner (Methodenaufrufe, Enums, fly_to, mine)"]
    S2["Stufe 2: Batterie- & Frachtmanagement (if / else, Bedingungen)"]
    S3["Stufe 3: Asteroidensuche & Radar (Schleifen: for, while, Iteration)"]
    S4["Stufe 4: Rohstoff-Klassifizierung (match, struct, Datentypen)"]
    S5["Stufe 5: Flottenkoordination (Vec, Rollenverteilung, Hilfsfunktionen)"]
    S6["Stufe 6: Rettungsmissionen & Deep Space (Kooperation & Verteidigung)"]

    S0 --> S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

### Stufe 0: Kolonisierung (Kein Code)
* Bauschiff per Mausklick manövrieren, Claim abstecken, Heimatbasis platzieren.
* Token kopieren, Projekt in Zed via `uhlaunch` starten.

### Stufe 1: Der erste Miner (Einfache Befehle & Enums)
* **Ziel:** Das erste Minenschiff fliegt zu einem vorgegebenen Asteroiden und baut Erz ab.
* **Rust-Skills:** Methodenaufrufe, Enums, Funktionsparameter.
* **Code-Beispiel:**
  ```rust
  pub fn decide(ship: &Ship, radar: &Radar) -> Action {
      if ship.distance_to(&radar.base_station) > 50.0 {
          Action::fly_to(radar.base_station.position)
      } else {
          Action::Stop
      }
  }
  ```

### Stufe 2: Energiemanagement (Verzweigungen: `if` / `else`)
* **Ziel:** Schiff verbraucht Energie beim Fliegen und Abbauen. Fällt die Energie unter 20 %, muss es zur Basis zum Auftanken zurückkehren.
* **Rust-Skills:** Boolesche Logik, Vergleichsoperatoren (`<`, `>`, `==`, `&&`).
* **Code-Beispiel:**
  ```rust
  if ship.energy < 20.0 {
      Action::fly_to(radar.base_station.position)
  } else if ship.is_cargo_full() {
      Action::fly_to(radar.base_station.position)
  } else {
      Action::mine(radar.closest_asteroid().id)
  }
  ```

### Stufe 3: Der Scanner (Wiederholungen: `for`-Schleifen & Listen)
* **Ziel:** Das Radar liefert eine Liste aller entdeckten Asteroiden `Vec<Asteroid>`. Der Schüler sucht den besten oder nächsten Asteroiden.
* **Rust-Skills:** `for asteroid in &radar.asteroids`, Zähler, Minimum-Suche.

### Stufe 4: Rohstoff-Klassifizierung (`match` & `struct`)
* **Ziel:** Asteroiden enthalten unterschiedliche Erze (Eisen für Schiffe, Eis für Treibstoff, Titan für Upgrades).
* **Rust-Skills:** Pattern Matching mit `match`, Struct-Felder auslesen.
* **Code-Beispiel:**
  ```rust
  match asteroid.resource_type {
      ResourceType::Titanium => Action::mine(asteroid.id),
      ResourceType::Iron => Action::mine(asteroid.id),
      ResourceType::Ice => Action::fly_to(other_pos),
  }
  ```

### Stufe 5: Flottenbau & Spezialisierung (Sammlungen, eigene Funktionen)
* **Ziel:** Der Schüler hat 3–5 Schiffe (1 Scout, 2 Miner, 1 Transporter). Jedes Schiff bekommt eine Aufgabe.
* **Rust-Skills:** Eigene Hilfsfunktionen `fn handle_miner(ship: &Ship) -> Action`, Kapselung.

### Stufe 6: Notruf & Rettungsmissionen
* **Ziel:** Ein Tier-2-Schiff hat den Funkbereich verlassen und treibt antriebslos. Ein zweites Schiff muss mit einem Traktorstrahl hinfliegen und es zurück in den Funkbereich schleppen.

---

## 4. Datenmodell (SpacetimeDB Rust-Tabellen)

```rust
// 2D Vektor im kontinuierlichen Raum
#[derive(SpacetimeType, Debug, Clone, Copy)]
pub struct Vec2 {
    pub x: f32,
    pub y: f32,
}

#[spacetimedb::table(accessor = player, public)]
pub struct Player {
    #[primary_key]
    pub identity: Identity,
    pub name: String,
    pub color_hue: u16,      // 0..360 für Teamfarbe
    pub score: u64,
}

#[spacetimedb::table(accessor = base_station, public)]
pub struct BaseStation {
    #[primary_key]
    #[auto_inc]
    pub base_id: u32,
    #[unique]
    pub owner: Identity,
    pub position: Vec2,
    pub signal_radius: f32,  // z.B. 1000.0 Pixel
    pub stored_ore: u32,
    pub stored_energy: u32,
    pub level: u8,
}

#[spacetimedb::table(accessor = ship, public)]
pub struct Ship {
    #[primary_key]
    #[auto_inc]
    pub ship_id: u32,
    #[index(btree)]
    pub owner: Identity,
    pub ship_tier: u8,       // 1: Einfach (Auto-Respawn), 2+: Wertvoll (Rettbar)
    pub position: Vec2,
    pub velocity: Vec2,
    pub heading_rad: f32,
    pub energy: f32,
    pub max_energy: f32,
    pub cargo_ore: u32,
    pub max_cargo: u32,
    pub is_stranded: bool,   // true bei Signal- oder Energieverlust
}

#[spacetimedb::table(accessor = asteroid, public)]
pub struct Asteroid {
    #[primary_key]
    #[auto_inc]
    pub asteroid_id: u32,
    pub position: Vec2,
    pub resource_type: u8,   // 0: Generic, 1: Iron, 2: Ice, 3: Titanium
    pub remaining_ore: u32,
    pub radius: f32,
}
```

---

## 5. Meilensteine & Umsetzungsfahrplan

```mermaid
flowchart TD
    M1["Meilenstein 1: SpacetimeDB Server Core & Vektormathematik"]
    M2["Meilenstein 2: Beamer-Ansicht (Dioxus Canvas mit Sternen & Schiffen)"]
    M3["Meilenstein 3: Web-Dashboard (Basenplatzierung & Token-Export)"]
    M4["Meilenstein 4: Schüler-Bot-SDK & Gitea-Template für Zed (uhlaunch)"]
    M5["Meilenstein 5: Spielmechaniken (Mining, Energie, Signalreichweite, Rettung)"]
    M6["Meilenstein 6: Lehrer-Admin-Panel & Didaktische Levelsteuerung"]

    M1 --> M2 --> M3 --> M4 --> M5 --> M6
```

1. **Meilenstein 1: Server Core (SpacetimeDB v2.11)**
   * Projektstruktur aufsetzen (`server/`).
   * Tabellendefinitionen für `Player`, `BaseStation`, `Ship`, `Asteroid`.
   * Vektor-Hilfsfunktionen (`Vec2` Addition, Distanz, Normalisierung).
   * Scheduled Tick-Reducer (3 Hz) für Bewegungs- und Positionsupdates.

2. **Meilenstein 2: Beamer-Display (`beamer/`)**
   * Dioxus-Webanwendung mit HTML5 2D Canvas.
   * Weltraumhintergrund, rendering von Megastation, Heimatbasen, Asteroiden und Schiffen.
   * Flotte visuelle Effekte: Schubschweife in Schülerfarben, Signalradien der Basen.
   * Sound-Trigger (Web Audio API) für Beamer-Audio.

3. **Meilenstein 3: Schüler-Web-Dashboard (`client-web/`)**
   * Spieler-Registrierung und Start-Bauschiff an der Megastation.
   * Maus-Navigation für das Bauschiff im Browser.
   * Button: "Heimatbasis errichten" -> Platziert die Basis und schaltet das Programmier-Dashboard frei.
   * "API-Token in die Zwischenablage"-Button.

4. **Meilenstein 4: Schüler-Template & SDK (`bot-template/` & `uhlaunch`)**
   * Dünnes, anfängerfreundliches Rust-Crate `space_bot_sdk`.
   * Einbettung in `uhlaunch` auf dem Gitea-Server `git.local.uhle.cloud`.
   * Saubere Autovervollständigung und Fehlermeldungen für den Zed-Editor.

5. **Meilenstein 5: Gameplay-Systeme**
   * Abbau-Laser und Erz-Transfer zur Basis.
   * Batterie-/Energieverbrauch und Auftanken an der Basis.
   * Signalverlust: Tier-1 Countdown & Respawn; Tier-2 Treibmodus & Traktorstrahl-Rettung.
   * Asteroidengürtel mit unterschiedlichen Erzen.

6. **Meilenstein 6: Lehrer-Konsole & Feinschliff**
   * Dioxus Admin-UI zum Freischalten von Kapiteln (Phase 1 bis 6).
   * Pause/Fortsetzen-Knopf für den Unterrichtsfluss.
   * Statistiken und Export für die Notengebung oder Klassen-Rückschau.
