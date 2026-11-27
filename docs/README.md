# Day-Ahead Price Forecast Service

A public, read-only API that forecasts the day-ahead electricity price for the **7 days after the last known
price day**, every 15 minutes, with a **P10–P90 uncertainty band**. It is the forecast module of the Lectoraat
Smart Energie of MNEXT. No account or API key is needed.

| Page | What |
|---|---|
| [API](api.md) | endpoints, response fields, caching and failover, example calls, and how to read the forecast |

Quick start:

```bash
curl -s --compressed "https://day-ahead-price-forecast.sendlab.nl/v1/forecast?zone=NL"
```

## Support

If this service is useful to you, please consider buying me a coffee. Your support lets me keep it running. Thank you!

<a href="https://www.buymeacoffee.com/abroeders"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="50"></a>
