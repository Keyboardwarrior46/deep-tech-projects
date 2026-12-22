# EV Charger Unit Economics Model

An Excel model of a 60 kW DC fast charger for fleets and depots. It shows whether the customer makes money from the charger and whether the manufacturer makes money from selling it. 101 live formulas, no errors.

**All inputs are illustrative assumptions, not Zenergize's or any company's data.** Change the input cells to test your own numbers.

## Sheets

1. How It Works
2. Inputs
3. Customer ROI
4. Maker Margin
5. Sensitivity

## Inputs

A scenario selector (Worst / Base / Best) feeds every sheet. The inputs are:

- Charger price
- Installation cost
- Rated power (60 kW)
- Average power used
- Hours of use per day
- Days per year
- Selling price per kWh
- Electricity cost per kWh
- Fixed electricity charges
- Maintenance %
- Software cost
- Year-6 module replacement %
- Discount rate
- Life (10 years)

## Views

- **Customer:** payback, NPV and IRR over 10 years.
- **Manufacturer:** cost per unit, gross margin and monthly break-even volume.
- **Sensitivity:** payback against hours of use per day and selling price per kWh.

## Results (illustrative)

Base case:

| Measure | Value |
|---|---|
| Payback | about 2.8 years |
| NPV | about Rs 10.4 lakh |
| IRR | about 32.7% |
| Manufacturer gross margin | about 26% |
| Break-even | about 11 chargers a month, at Rs 25 lakh monthly fixed cost and 20 chargers sold a month |

- **Worst case:** never pays back, NPV about minus Rs 15.9 lakh.
- **Best case:** payback under 1 year.

## Main finding

Payback depends mostly on how many hours a day the charger is used, so the selling priority is finding customers who keep chargers busy.
