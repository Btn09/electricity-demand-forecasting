# Day-Ahead Electricity Demand Forecasting

**English** | [Türkçe](README.tr.md)

A system that forecasts the **next day's 24-hour consumption** of 315 electricity customers. Electricity distribution and
supply companies buy electricity one day in advance on the day-ahead market; the better the forecast, the lower the
imbalance cost.

- A comparison of simple baselines (same as yesterday, same as last week), **LightGBM** and a **neural network**
- A single global model for all customers: each customer is scaled by their own average
- Holiday effects: Portuguese public holidays added as features
- **Uncertainty:** an 80% prediction interval for every hour (10th and 90th percentiles)
- FastAPI service, tests, Dockerfile

![total load](reports/figures/toplam_yuk.png)

## Data

[UCI ElectricityLoadDiagrams20112014](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014):
15-minute consumption of 370 customers in Portugal between 2011 and 2014. I converted it to hourly kWh and used 2012-2014;
I removed 55 customers that were not yet connected at the start of 2012, leaving 315 customers.

| Split | Period | Days |
| --- | --- | --- |
| Training | 2012-01-08 → 2014-06-30 | 905 |
| Validation (early stopping) | 2014-07-01 → 2014-09-30 | 92 |
| Test | 2014-10-01 → 2014-12-31 | 92 |

At the end of each day, the next day is forecast using only data up to that day; over the test period that is 92 days × 315
customers × 24 hours.

## Models

- **LightGBM:** each row is a (customer, day, hour). Features: consumption at the same hour on each of the last 7 days,
  yesterday's mean, maximum and minimum, hour, day of week, month, customer size, and whether the target day and the previous
  day are holidays. 6.8 million training rows, absolute error loss.
- **Neural network:** a 3-layer network that takes the 168 hours of the last 7 days plus calendar information and predicts
  all 24 hours together. The output is learned as a correction added to yesterday's profile (residual connection).
- **Prediction interval:** separate LightGBM models for the 10th and 90th percentiles (quantile loss).

## Results (test, October-December 2014)

| Model | Customer-level WAPE | Median customer WAPE | Total load MAPE | Training |
| --- | --- | --- | --- | --- |
| Same as yesterday | 8.52% | 8.44% | 4.52% | |
| Same as last week | 9.65% | 8.82% | 5.89% | |
| LightGBM | 6.54% | 6.26% | 3.40% | 3 min |
| Neural network | 6.68% | 6.38% | **3.19%** | 19 s |
| **Average of LightGBM + neural network** | **6.43%** | **6.14%** | 3.23% | |

- **WAPE:** total absolute error / total consumption. Median: the median of customers' own WAPE values (excluding 1 customer
  with no consumption in the test period).
- **Total load MAPE:** hourly percentage error for the sum of all 315 customers; this is the amount a supplier buys on the market.

Compared to the best simple baseline, error dropped by 25% at the customer level and 29% for the total load. The average
of the two models is better than either one; LightGBM and the neural network make different errors.

**Prediction interval:** the 80% interval covers 77.6% of the actual values (target 80%); its average width is 18.8% of
consumption. So the interval is both narrow and reliable.

![single customer](reports/figures/tek_musteri.png)

### Holidays

The first attempt had no holiday information, and the worst day of the test period was **25 December**: total consumption
drops 44% below normal that day and 23 customers use no electricity at all (businesses are closed). After adding Portuguese
public holidays (target day and previous day) as features:

| | No holiday information | With holiday information |
| --- | --- | --- |
| Customer WAPE | 6.54% | 6.43% |
| Total load MAPE | 3.40% | 3.23% |
| 25 December WAPE | 65% | 48% |
| 26 December WAPE | 17% | 11% |

Christmas is still the hardest day: there are only two Christmases in the training data and every customer reacts to the
holiday differently. A real system should use a separate model for holidays or each customer's past holiday behavior.

![daily error](reports/figures/gunluk_hata.png)

## API

```bash
uvicorn api.app:app      # http://127.0.0.1:8000/docs
```

| Endpoint | Description |
| --- | --- |
| `GET /musteriler` | Customers known to the model |
| `POST /tahmin` | Customer, target date and the 168 hourly values of the last 7 days → 24-hour forecast and 80% interval |

```json
{"musteri": "MT_100", "hedef_tarih": "2014-10-21", "gunluk_toplam": 1409.26,
 "saatler": [{"saat": 0, "tahmin": 7.301, "alt": 7.269, "ust": 9.74}, "..."]}
```

(`gunluk_toplam`: daily total, `saatler`: hours, each with the forecast and the lower/upper bounds.)

With Docker:

```bash
docker build -t electricity-demand-forecasting .
docker run -p 8000:8000 electricity-demand-forecasting
```

## Running

```bash
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Download the zip from the UCI page and put `LD2011_2014.txt` from it in `data/indirme/`.

```bash
python -m src.veri       # convert to hourly data
python -m src.egit       # models, test results, figures (~4 minutes)
pytest
```

## Project structure

```
src/
  veri.py          hourly kWh from 15-minute data, splits
  ozellikler.py    LightGBM features, neural network input, holidays
  ag.py            day-ahead neural network
  egit.py          training, comparison, interval coverage, figures
  cikarim.py       single customer forecast (for the API)
api/app.py         FastAPI service
tests/             API tests
models/            LightGBM (median, 10%, 90%), neural network, customer scales
reports/           results, daily errors, figures
```

## Limitations

- There is no weather data (temperature); it is one of the most important external drivers of electricity demand, and adding
  it would lower the error, especially in summer and winter.
- The model only forecasts for the 315 customers it saw in training; a new customer needs scale information.
- Intervals are per hour; there is no direct interval for the daily total.

## Author

Batın Dikilitaş, Kocaeli University, Artificial Intelligence and Machine Learning
