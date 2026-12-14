# Homestead theme for Home Assistant

A warm, modern theme with **dark and light modes**: amber and teal accents, soft glowing gradient backgrounds, frosted cards and rounded corners. It also styles [Mushroom](https://github.com/piitaya/lovelace-mushroom) cards and chips if you use them.

Pairs with the [Homestead hero card](https://github.com/itsasolid4fromme/homestead-hero-card), a greeting banner whose sky follows the time of day.

![Homestead hero card](https://raw.githubusercontent.com/itsasolid4fromme/homestead-hero-card/main/images/preview.png)

## Install

[![Open your Home Assistant instance and open this repository.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=itsasolid4fromme&repository=homestead-theme&category=theme)

1. Click the button above. It opens this repository in your Home Assistant's marketplace (or in HACS on older versions).
2. Click **Download**.
3. Pick the theme: click your name at the bottom of the sidebar, then set **Theme** to **Homestead**. It follows your light/dark setting.

To make it the default for everyone in the house, go to **Developer tools → Actions**, choose `frontend.set_theme`, and run it with:

```yaml
action: frontend.set_theme
data:
  name: Homestead
  mode: dark      # run it again with "mode: light" to set the light-mode default too
```

<details>
<summary>Theme not showing up?</summary>

Your `configuration.yaml` needs this line (new installs already have it). Add it if it's missing, then restart Home Assistant:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

If the line is there, run `frontend.reload_themes` from **Developer tools → Actions**.
</details>

<details>
<summary>Manual install</summary>

Copy `themes/homestead.yaml` into the `themes` folder of your Home Assistant config directory, then run `frontend.reload_themes`.
</details>
