# How the forecast model works

This page explains what the forecast service predicts, which data goes in and how the model turns it into a price
with an uncertainty band.

## In short

- **Model type:** gradient-boosted decision trees ([LightGBM](https://lightgbm.readthedocs.io/)).
- **Target:** the day-ahead price **relative to the marginal cost of a gas-fired power plant**, per quarter hour.
- **Structure:** one set of models per forecast day (1 to 7 days ahead), each with a median model and two quantile
  models: 7 × 3 = **21 models** per bidding zone. Luxembourg shares the German market and is served from the German forecast.
- **Uncertainty:** the P10 and P90 quantile models, widened or narrowed by a calibration step so that about **80 %**
  of the actual prices fall inside the band.
- **Refresh:** the forecast is recomputed every hour (every 15 minutes while waiting for the day-ahead prices of
  the next day). The models are retrained every night.

## What is predicted

Electricity prices follow fuel and carbon prices to a large extent. Predicting the raw price would force the model to
learn this level from scratch every time gas gets more expensive or cheaper. Instead the model predicts a **ratio**:

```
cost  = gas_price / 0.52 + 0.36 × co2_price      (EUR/MWh, marginal cost of a gas-fired plant)
y     = day_ahead_price / cost
price = y × cost
```

The factor 0.52 is the efficiency of a modern gas plant and 0.36 the tonnes of CO₂ emitted per MWh of electricity.
Dividing by `cost` removes the inflation-like effect of the fuel price, so a cheap year and an expensive year
become comparable and the model learns the *shape* of the price: when wind, sun, demand and the time of day make
electricity cheap or expensive relative to gas. To get a price back, the predicted ratio is multiplied by the
cost of the last known day and converted to EUR/kWh.

The forecast is made per **quarter hour** (96 values per day). Days with 23 or 25 hours are handled on the local
clock.

## The data

All inputs are known **before** the day that is predicted; nothing from the target day itself is used.

### Calendar

| Feature | Meaning |
|---|---|
| `slot`, `quarter` | quarter hour of the day (0–95) and its position within the hour (0–3) |
| `weekday`, `month` | day of the week and month |
| `doy_sin`, `doy_cos` | day of the year as a circle, so 31 December is next to 1 January |
| `holiday_zone` | public holiday in the zone that is forecast |
| `holiday_nl`, `holiday_de` | public holiday in the Netherlands / Germany |
| `christmas` | 24 December to 1 January |

### Recent prices

The last known day is the day the forecast starts from. All prices are divided by that day's `cost`, so they are
ratios like the target.

| Feature | Meaning |
|---|---|
| `p_last_slot` | price of the same quarter hour on the last known day |
| `p_last_mean`, `p_last_min`, `p_last_max` | mean, lowest and highest price of the last known day |
| `p_week_mean` | mean price over the last 7 known days |
| `p_week_slot` | mean price of the same quarter hour over the last 7 known days |
| `p_lag7_slot` | price of the same quarter hour exactly one week before the target day |

### Fuel and carbon

`log_cost` (the logarithm of the marginal cost), `gas` (gas price), `co2` (carbon price) and `gas_share` (the part
of the marginal cost that comes from gas). They are the most recent values known when the forecast is made.

### Weather

The weather is the main driver of the difference between a cheap and an expensive day. Every zone has its own set
of locations, because the price is set by wind and sun in the whole region around it: **19** for the Netherlands
(including the North Sea wind-farm areas, Germany, Belgium, Denmark and France), **10** for Belgium, **11** for
Germany and **13** for France. The numbers below describe the Dutch set.

Per location, three variables per quarter hour:

- wind speed at 100 m height (wind power),
- shortwave radiation (solar power),
- temperature at 2 m (heating and cooling demand).

That gives 57 weather features. On top of that come four summaries: the mean wind over all locations, the mean wind
over the Dutch locations, the mean radiation and the mean temperature.

## One model per forecast day

A forecast for day 1 is much more reliable than a forecast for day 7: the weather forecast itself loses accuracy
with every extra day. So each forecast day has its own models. They differ in two ways:

- The **weather inputs** are the weather forecasts that were issued *h days before* the target day. The model learns
  how far it can trust a weather forecast of that age, instead of being trained on perfect weather.
- The **price inputs** are taken from the last known day, which lies `h` days before the target day.

Training with the same kind of input the model sees in production keeps the accuracy figures honest.

## The uncertainty band

For every forecast day three models are trained on the same data with a *quantile* loss: one for the median
(the value shown as the forecast), one for the 10th percentile (P10) and one for the 90th percentile (P90). The true
price should end up below P10 in 10 % of the cases and above P90 in 10 % of the cases, so 80 % lies in between.

Raw quantile models are usually a little too narrow or too wide. A **calibration** step fixes that: the most recent
60 days are held out of the training, the models predict them, and two factors (one for the lower, one for the upper
side) are derived from the observed errors so that the band covers about 80 % of the actual prices. The band is
also forced to be consistent, so P10 ≤ value ≤ P90 always holds.

## Training

- **Frequency:** every night, with all history that is complete. A new model set only replaces the current one when
  it passes a sanity check; if training fails, the existing models keep running.
- **Validation:** for each forecast day the models are first trained without the last 60 days. Those 60 days give the
  error (MAE, bias) and the band coverage that the service reports, and the calibration factors. The final models
  are then retrained on all data, including those 60 days.
- **Settings:** 800 boosting rounds, learning rate 0.03, trees with up to 31 leaves, at least 40 rows per leaf,
  80 % of the features per tree and L2 regularisation. A forecast day needs at least 500 complete rows to train.
- **Missing data:** rows where the price, the cost or any input is missing are left out of the training.

## Producing a forecast

1. Load the newest known prices, fuel and carbon prices and the latest weather forecasts.
2. For each of the 7 forecast days, build the 96 feature rows and run the three models.
3. Convert the ratios back to EUR/kWh with the cost of the last known day and apply the calibration to the band.
4. Publish the result as the [API response](api.md), together with the last two known days and a `stale` flag that
   turns on when the inputs are more than a few hours old.

When new day-ahead prices are published (about 13:00 local time) the last known day moves one day forward and the
forecast is recomputed immediately, so the first forecast day always is the day after the newest known prices.

## Limitations

- Single quarter hours are noisy. Averages over an hour or a day are more reliable than one quarter hour, and the
  further ahead, the more so.
- Events that happen after the last data refresh, such as a power plant outage, a failing interconnector or a sudden
  fuel price shock, are not known to the model and show up as errors outside the band.
- The accuracy decreases with the forecast day, mainly because the weather forecast does. See the
  integration's accuracy figures for the measured deviations.
