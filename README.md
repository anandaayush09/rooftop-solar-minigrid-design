# Rooftop Solar Policy and Mini-Grid Design

Course project for TD619 (Energy Policy and Planning), Centre for Technology Alternatives for Rural Areas,
IIT Bombay. Guide: Prof. Anand B. Rao. January to April 2025; both reports are dated April 2025.

## Team

Five members: Garv Gupta, Prateek Tambia, Aayush Anand, Gaurav Jindal, Ravi Kant Singh.

**My part:** state policy review, consumer surveys and stakeholder interviews, mini-grid load analysis in Python
and HOMER modelling, economics, and household system sizing.

## 1. Residential grid-connected rooftop solar

- Compared India with the USA, China, Brazil and Australia.
- Reviewed policy, subsidy and metering in Delhi, Uttar Pradesh, Rajasthan, Punjab and Madhya Pradesh.
- Interviewed five stakeholders and surveyed households with rooftop solar.
- Recommended three areas of reform: financial accessibility, digital infrastructure, and awareness and training.
- Sized systems for five households:

| City | Capacity (kW) | Simple payback (years) |
|---|---|---|
| Jaipur | 4.5 | 6.57 |
| Jabalpur | 3.5 | 7.22 |
| Ghaziabad | 6.5 | 7.74 |
| Patiala | 6.0 | 6.51 |
| Moradabad | 3.5 | 7.52 |

## 2. Solar and battery mini-grid for Manacha Amba village

- Used 2021 to 2024 load data from the existing mini-grid, processed in Python (average 10.6 kWh a day, peak
  1.94 kW).
- HOMER least-cost design with a 7-year battery life: 9.35 kW PV, 28 x 1 kWh lead-acid batteries, 1.68 kW
  converter, net present cost USD 12,552, levelised cost of energy USD 0.153/kWh. With a 5-year battery life the
  cost rises to USD 0.168/kWh.
- Net present value at 8% over 25 years, with one battery replacement at year 10: negative at INR 13/kWh
  (about -INR 1.65 lakh), positive at INR 21/kWh (about +INR 1.65 lakh) and INR 26/kWh (about +INR 3.70 lakh).

## Known limitations

- The 14.4 kW figure in the mini-grid report is a hand estimate for two days of autonomy, not a HOMER result,
  and the panel arithmetic around it is inconsistent. Use the HOMER results above.
- The report says the HOMER design matched the existing system (6.72 kW array); the results table does not.
- One battery replacement at year 10 does not match the 5 to 7 year battery life used in HOMER. With more
  frequent replacement, the value at INR 21/kWh is marginal or negative.
- Zero operation and maintenance cost was assumed for PV, batteries and converter in HOMER.
- Rooftop sizing multiplies measured insolation by a clearness index, which probably counts it twice and
  oversizes the systems. Cost and tariff inputs behind the payback figures are not shown.
- The HOMER file and the Python load script are not included.
- Surveys are a small, non-random sample. Completed survey forms are not included because they hold personal data.

## Contents

| Path | What it is |
|---|---|
| `report/TD619 Residential Rooftop Solar Policy Report.pdf` | Policy report (signed declaration pages removed) |
| `report/TD619 Solar Mini-Grid Design Report.pdf` | Mini-grid report (signed declaration pages removed) |
| `data/rooftop-solar-consumer-survey-questionnaire.md` | Blank consumer survey questionnaire |
