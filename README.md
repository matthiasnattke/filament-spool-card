<p align="center">
  <img src="https://raw.githubusercontent.com/matthiasnattke/filament-spool-card/main/images/icon.png" alt="" width="96" height="96">
</p>

# Filament Spool Card

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=matthiasnattke&repository=filament-spool-card&category=plugin"><img src="https://img.shields.io/badge/Home%20Assistant-Marketplace-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white" alt="Home Assistant Marketplace"></a>
  <a href="https://github.com/matthiasnattke/filament-spool-card/releases/latest"><img src="https://img.shields.io/github/v/release/matthiasnattke/filament-spool-card?style=for-the-badge&label=Release" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/matthiasnattke/filament-spool-card?style=for-the-badge" alt="License"></a>
  <a href="https://buymeacoffee.com/couch"><img src="https://img.shields.io/badge/Buy%20me%20a-coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>
</p>

Your [Spoolman](https://github.com/Donkie/Spoolman) filament stock as a Home Assistant card: every spool is drawn as a roll in its filament colour, and the roll gets thinner as it is used up. Tap a spool to change it, and the change goes straight to Spoolman.

![Preview](images/preview.png)

- **Edit the amount:** subtract what a print used (default) or set the remaining weight. Decimal comma and decimal point both work.
- **Tool heads:** load a spool onto a tool head (Spoolman extra field `active_toolhead`). If another spool sits on that head, it is moved back to your storage location first.
- **Location:** move spools between locations; spools are grouped by location.
- **New spools:** create spools – and, if needed, new filaments and vendors – right from the card.
- **Prices and costs:** store the price of a spool; the card estimates what a print cost and what your stock is worth.
- **Running low (optional):** spools below a threshold are listed with their remaining weight.
- **Stock by material (optional):** totals per material, with value.

Texts are available in **all languages of Home Assistant** and follow the user's language.

## Requirements

- The [Spoolman integration](https://github.com/Disane87/spoolman-homeassistant) for Home Assistant (installable via HACS). The card reads its `sensor.spoolman_spool_*` entities and uses its `spoolman.patch_spool` and `spoolman.use_spool_filament` actions.
- For tool heads: an extra field `active_toolhead` (type text) on spools in Spoolman (*Settings → Extra fields → Spools*).
- For creating spools: a `rest_command` (see below), because the integration has no action for that yet.

## Installation

### 1. Home Assistant Marketplace (recommended)

This card is not in the default list, so it is added once as a custom repository.

1. Click the button below and confirm adding the repository.
   Without the button: **Settings > Marketplace** → ⋮ → *Custom repositories* → `https://github.com/matthiasnattke/filament-spool-card`, type *Dashboard*.
2. Open **Filament Spool Card**, click **Download** and confirm.
3. Reload the browser (in the app: pull down to refresh).
4. Edit a dashboard → **Add card** → search for **Filament Spool Card**. It starts with an example config.

<a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=matthiasnattke&repository=filament-spool-card&category=plugin"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Open your Home Assistant instance and open this repository in the Marketplace."></a>

> [!TIP]
> Updates then appear under **Settings > Updates**, next to the Home Assistant updates.

### 2. Manual installation

1. Download [`filament-spool-card.js`](https://github.com/matthiasnattke/filament-spool-card/raw/main/filament-spool-card.js) and, for languages other than English and German, [`filament-spool-card-lang.js`](https://github.com/matthiasnattke/filament-spool-card/raw/main/filament-spool-card-lang.js).
2. Copy both to the same folder, `<config>/www/`. Only the first one is added as a resource.
3. **Settings > Dashboards** → ⋮ → **Resources** → add `/local/filament-spool-card.js` as *JavaScript module*.
4. Reload the browser.

### Creating spools (optional)

Add this to `configuration.yaml`, replace the address with your Spoolman server and restart Home Assistant:

```yaml
rest_command:
  spoolman_api:
    url: "http://192.168.1.10:7912/api/v1/{{ path }}"
    method: post
    content_type: "application/json"
    payload: "{{ data | to_json }}"
```

Without it, everything except *New spool* works.

## Options

All common options can be set in the **visual editor**. From Home Assistant 2026.6 on, the card is also **suggested** when you add a card *by entity* and pick a Spoolman spool.

| Option | Default | Description |
|---|---|---|
| `title` | *Filament stock* | Card title |
| `entities` | all spools | List of `sensor.spoolman_spool_*` entities to show |
| `location` | – | Show only spools at this location |
| `printer_location` | – | Location of your printer. Spools there with a tool head get a `T1`… badge |
| `storage_location` | – | Where a spool goes when it is taken off a tool head (e.g. `Box`). Without it, the head is only cleared |
| `hide_loaded` | `false` | Hide spools that sit on a tool head – handy next to a printer card |
| `toolheads` | `5` | Number of tool heads to offer |
| `low` | `100` | Below this many grams a spool counts as running low (shown in red) |
| `summary` | `false` | Show the *Running low* and *Stock by material* blocks |
| `show_low` | `true` | With `summary`: `false` hides the *Running low* block |
| `show_materials` | `true` | With `summary`: `false` hides the *Stock by material* block |
| `currency` | `EUR` | Currency for prices and costs (ISO code, e.g. `USD`) |
| `editable` | `true` | `false` makes the card read-only (tap shows the details) |
| `api_service` | `spoolman_api` | Name of the `rest_command` used for creating spools |
| `wait_ms` | `1500` | Pause between taking the old spool off a head and loading the new one |

Prices are taken from the spool (*price*) and, if it has none, from the filament. The cost of a print is the used weight times price per gram.

### Examples

```yaml
type: custom:filament-spool-card
printer_location: Printer
storage_location: Box
summary: true
```

Next to a printer card, showing only what is not loaded:

```yaml
type: custom:filament-spool-card
title: Spool storage
printer_location: Printer
storage_location: Box
hide_loaded: true
```

## Deutsch

Die Karte zeigt deinen Filamentbestand aus Spoolman als Rollen in der jeweiligen Farbe. Antippen öffnet die Bearbeitung: Verbrauch abziehen (Standard) oder Restmenge setzen, Druckkopf und Lagerort wählen, Preis der Spule eintragen. Alles wird direkt in Spoolman gespeichert. Komma und Punkt funktionieren beide.

Mit `summary: true` zeigt die Karte zusätzlich, welche Spulen bald leer sind, und den Bestand nach Material mit Gesamtwert. Beide Blöcke lassen sich einzeln mit `show_low: false` bzw. `show_materials: false` ausblenden. Neue Spulen lassen sich anlegen, sobald der `rest_command` oben in der `configuration.yaml` steht. Die Oberfläche folgt der Spracheinstellung in Home Assistant.

## Accessibility and languages

- Everything that can be tapped also works with the keyboard (Tab, Enter, Space) and shows a visible focus.
- Drawings and fields have names for screen readers.
- Animations stop when the system asks for reduced motion.
- Text contrast is checked in the light and dark default theme (WCAG AA).
- Numbers follow your Home Assistant profile; set `currency` for prices.
- Texts are available in all 65 languages and variants Home Assistant offers. English and German are maintained by the author; the others were translated by an AI (Claude) and still need a native speaker's eye. **Something sounds odd? [Improving a translation](TRANSLATING.md) takes two minutes and no programming.**

## ☕ Support this project

I build these cards in my free time. If one of them makes your dashboard nicer, you are welcome to buy me a coffee – completely voluntary, and thank you!

<a href="https://buymeacoffee.com/couch"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>

## License

MIT – see [LICENSE](LICENSE).
