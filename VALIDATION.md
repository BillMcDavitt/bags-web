# Validation record · Beta 1

One saved Wilcock & Crowe run matched the workbook to floating-point precision across 26 discharges and seven grain classes (182 rates). This comparison covers one input set. The other five methods and the calibration routines still need independent numerical checks.

## Workbook comparison

The test opened a privately held BAGS 2008.11 Update 01 workbook in Chromium, read its saved Input sheet and recalculated Wilcock & Crowe using the surveyed section with Manning correction. It compared unrounded rates in kg/min divided by 2,650 kg/m³ and 60 s/min to the stored m³/s values in Storage!AA1:AG26. Maximum absolute relative difference was below 2 × 10⁻¹⁴. The test used cached results without executing Excel. The private dataset is excluded from this repository.

## Two-tab workbook checks

Reviewed the six equation help routines, slope form, grain input branches and sampling prompts in BAGS_2008_11_Update01.xlsm without executing macros. All six methods accept survey or width and require slope. The template uses surveyed geometry. The Equation guide describes the original alternatives and the web-specific Bakke sample D50 input.

In Chromium, imported the synthetic Metric and English examples for each method. The 26 calculated total transport rates matched between units for each method. A single-flow Wilcock & Crowe case also matched. This checks unit consistency only. Numerical comparison to the original workbook remains limited to the earlier case above.

## Scope and limitations

- The synthetic example exercises all six methods with width and surveyed geometry, single flows, rating curves and flow duration inputs. These functional tests do not establish predictive accuracy.
- Cross sections use 1,000 strips and 50 depth intervals. Higher stages extrapolate at fixed wetted perimeter. Check bank limits, units, slope and roughness.
- Workbook import reads saved inputs for one selected equation. For legacy imports, re-enter calibration observations. The two-tab template imports samples for fitting. Verify all parameters. Calibration uses bounded log-error searches that may differ from VBA.
- Compare additional projects, especially low flows, floodplains, calibrated parameters and long-term loads, against the original software and measurements before relying on the estimates.
