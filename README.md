# CIMHex Weather Map (card)

Lovelace card for the CIMHex weather map (Météo-France AROME forecast + past rain).

Install via the **marketplace** (custom repository, type *Dashboard*), or manually
copy `weathermap-card.js` to `config/www/community/weathermap-card/` and add it as
a `module` resource.

## Card options

```yaml
type: custom:weathermap-card
proxy_base: http://homeassistant.local:8099
layer: TOTAL_PRECIPITATION__GROUND_OR_WATER_SURFACE
height: 500
center: [46.6, 2.4]
zoom: 6
home: [48.85, 2.35]
opacity: 0.8
play_ms: 700
```

Requires the CIMHex proxy **Application** running (port 8099).

Weather data © Météo-France — attribution required.

## License

MIT — see LICENSE.