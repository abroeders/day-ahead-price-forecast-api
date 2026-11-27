# Day-Ahead Price Forecast Service

A public, read-only API that forecasts the day-ahead electricity price for the **7 days after the last known
price day**, every 15 minutes, with a **P10–P90 uncertainty band**. It is the forecast module of the Lectoraat
Smart Energie of MNEXT. No account or API key is needed.

| Page | What |
|---|---|
| [API](api.md) | endpoints, response fields, caching and failover, example calls, and how to read the forecast |
| [Model](model.md) | what is predicted, which data goes in, how the model and the P10–P90 band work, training |

Quick start:

```bash
curl -s --compressed "https://day-ahead-price-forecast.sendlab.nl/v1/forecast?zone=NL"
```
