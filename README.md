# Weather Forecast Card Feature

> [!WARNING]
> This card feature is experimental, and breaking changes may occur.

A custom Home Assistant tile card feature that renders weather forecast slots with support for daily, hourly, twice daily, and legacy forecast modes.

<!-- markdownlint-disable MD034 -->

https://github.com/user-attachments/assets/b9081de3-0d2e-4199-a740-d3970a38eb78

<!-- markdownlint-enable MD034 -->

<img width="1563" height="833" alt="image" src="https://github.com/user-attachments/assets/ca84aabc-7780-42ba-ba49-f26254e1ddff" />

<!-- markdownlint-disable MD034 -->

Original from https://github.com/home-assistant/frontend/pull/51559 which is not a good fit for main repo, so was moved here.

<!-- markdownlint-enable MD034 -->

Some other concerns raised on that PR are not resolved at time of writing. Support will be limited, but contributions and fixes welcome.

<!-- ha-marketplace:exclude-start -->

## Installation

### Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=timmo001&repository=ha-card-feature-weather-forecast&category=plugin)

1. Open the repository in the Marketplace with the button above, or add `https://github.com/timmo001/ha-card-feature-weather-forecast` as a custom repository of the type **Dashboard**
2. Select **Install**
3. Reload your browser

The Marketplace adds the dashboard resource for you.

### Manual

1. Download `ha-card-feature-weather-forecast.js` from the [latest release](https://github.com/timmo001/ha-card-feature-weather-forecast/releases/latest)
2. Put it in the `www` folder of your configuration
3. Add `/local/ha-card-feature-weather-forecast.js` as a dashboard resource of the type **JavaScript module**

### Publish to a running Home Assistant (SSH)

Copy `.env.example` to `.env`, set `PUBLISH_TARGET` (and optional `PUBLISH_PORT`), then run:

```bash
pnpm publish-to-local
```

This builds and syncs `dist/ha-card-feature-weather-forecast.js` to `/config/www/community/ha-card-feature-weather-forecast/` on the remote.

<!-- ha-marketplace:exclude-end -->

## Usage

Add the feature to a tile card in YAML:

```yaml
type: tile
entity: weather.home
features:
  - type: custom:hui-weather-forecast-card-feature
    forecast_type: daily
    forecast_slots: 12
    round_temperature: false
```
