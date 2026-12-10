# Engineering note: validating a browser-only FDM quotation calculator

**Status:** AI-assisted project documentation, 10 December 2026. This is a demonstration using synthetic inputs, not an account of operating a print workshop.

## Problem and model

A quotation based only on filament weight ignores energy, machine wear and failed attempts. The calculator estimates one successful unit's expected cost and adds a target contribution margin and revenue-based fees. All monetary inputs are Vietnamese dong (VND).

Let M = grams × filament price per kg / 1000, E = hours × watts × electricity tariff / 1000, W = hours × wear cost per hour, and p = failure probability expressed as a fraction. With equal-cost independent attempts and p < 1, expected print cost is (M + E + W)/(1 − p). Finishing labor and packaging are charged once per successful unit.

For cost C, target margin m and revenue fee f, the unrounded selling price is max(C/(1 − m − f), minimum price), with m + f < 1. Round upward to a multiple of 1,000 VND, multiply by quantity, and subtract fees and expected costs to estimate contribution. Contribution is not net profit.

## Reproduce the example

Open [the online calculator](https://income.dichvusinhvien.id.vn/print3d.html), or extract the free release ZIP and open print3d.html in a modern browser. The default example uses 100 g, 250,000 VND/kg, 3 h, 150 W, 3,000 VND/kWh, 5,000 VND/h machine wear, 15,000 VND labor, 5,000 VND packaging, 10% failure, 30% margin, zero revenue fee, one unit and no minimum price.

| Output | VND |
|---|---:|
| Material | 25,000 |
| Electricity | 1,350 |
| Machine wear | 15,000 |
| Expected retry allowance | 4,594.44 |
| Expected unit cost | 65,944.44 |
| Rounded unit price | 95,000 |
| Expected contribution | 29,055.56 |

## Regression verification

On 10 December 2026, seven assertions ran in Node.js against the quote function extracted from the currently deployed HTML on the project workstation. No third-party API or real customer data was used.

| Case | Expected result | Observed |
|---|---|---|
| Default example | 95,000 VND; unit cost within 0.001 VND of 65,944.444444 | PASS |
| Quantity 3 | 285,000 VND total | PASS |
| Minimum price 110,001 | Round up to 111,000 VND | PASS |
| Failure probability 0% | Zero retry allowance | PASS |
| Failure probability 100% | Reject | PASS |
| Margin 90% + fee 10% | Reject | PASS |
| Fractional quantity 1.5 | Reject | PASS |

These are pure function checks, not browser end-to-end tests or verification of physical print costs. The current test extracted code from the project's deployed HTML; it did not establish byte-for-byte equality with every archived release.

## Known limitations and next verification

The model assumes identical retry costs, independent failure probabilities, and no partial recovery of material. It excludes taxes, shipping and fixed overhead not entered by the operator. Measure actual power and failure data before using estimates in commercial quotes. Browser clipboard, print rendering, mobile layout and workshop calibration require separate testing. No payment processing is included. This documentation does not grant an open-source license or promise a commercial service.

