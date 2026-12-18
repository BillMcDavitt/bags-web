# BAGS Web — An Independent Browser-Based Adaptation

**Beta — Validation in Progress** · [Launch BAGS Web](https://billmcdavitt.github.io/bags-web/)

Compare bedload estimates at different discharges, inspect grain fractions and export results. Start with the synthetic example or open a BAGS 2008 workbook in a current browser. The application processes selected files locally and does not execute Excel macros. Save a JSON project before closing the page.

## Excel input template

[Download the sample workbook (.xlsx)](https://billmcdavitt.github.io/bags-web/BAGS-input.xlsx)

1. Read **Equation guide** and choose **Metric** or **English**, then select an equation in **B3**. All example measurements are synthetic. No macros are included.
2. Replace the slope in B4 and check Manning’s n in B6. Enter station and elevation in A–B starting on row 10.
3. For average transport, leave B5 blank and fill C–D with discharge and exceedance (100 down to 0). For a single flow, enter it in B5 instead.
4. Replace surface (E–F) or substrate (G–H) grain data as indicated. For fitting, include measured discharge and load with gravel percentage (I–K for Wilcock 2001) or load D50 (I, J, L for Bakke).
5. Clear leftover example rows. Keep the sheet names and layout, save as .xlsx and choose **Open file** in BAGS Web. Choose the tab you edited. The two tabs are independent. Review the inputs before using results.

| Worksheet | Survey | Slope | Discharge | Grain size and sample D50 | Bedload |
|---|---|---|---|---|---|
| Metric | m | m/m | m³/s | mm | kg/min |
| English | ft | ft/ft | ft³/s | in | lb/min |

BAGS Web keeps English surveys and flows in feet and ft³/s. It converts inches to mm and lb/min to kg/min. Enter percentages from 0 to 100 on either tab.

The guide follows the equation help and input forms in BAGS 2008.11 Update 01. Both tabs use a survey and full bed grain distributions. Original BAGS also offers bankfull width, substrate D50 alone for Parker, Klingeman & McLean, and surface fractions with D65 for Wilcock (2001). For Bakke, the web fit uses each sampled load’s D50 in place of its full distribution.

## Data inputs

Select metric (m, m³/s) or US customary (ft, ft³/s). Enter reach slope as a ratio, bankfull width or a survey, and a single discharge or range. Check Inputs for your selection for the grain data and calibration your models require.

Paste separate numeric CSV tables into the matching fields without headers. Open file accepts the two-tab template, a BAGS 2008 XLSM workbook or a saved JSON project.

Survey — station, elevation in the selected length units.

Surface or substrate — grain size (mm), cumulative percent finer (0–100). Use separate distributions.

Flow duration — increasing discharge, decreasing exceedance (%) from 100 to 0. For daily records enter one discharge per line without dates.

Calibration — discharge, total load (kg/min), then gravel percentage for two-fraction or load D50 (mm) for Bakke. Supply at least two observations when fitting.

Surface grain distribution example

```csv
0.5,0
1,4
2,12
4,17
8,25
16,38
32,58
64,83
128,100
```

## Downloads

Select CSV or Excel (.xlsx) beside Download results for discharge and bedload rates for all selected models. Save project keeps editable inputs in JSON.

## Attribution

U.S. Forest Service staff contributed to the original BAGS project. The USDA Forest Service distributes BAGS (Bedload Assessment in Gravel-bedded Streams), a public-domain government program. This adaptation uses the November 2008 Excel workbook, Update 01.

Dr. Yantao Cui designed and coded the original BAGS software. The workbook names John Pitlick, Peter Wilcock, John Potyondy, Paul Bakke and Yantao Cui as major technical contributors.

Bill McDavitt of The Channel Restorationist initiated and coordinated the web adaptation. He had no role in developing the original spreadsheet, VBA code or transport equations. OpenAI’s ChatGPT and Codex generated the browser code using the original VBA as a reference.

This independent adaptation has no official affiliation with or endorsement from the USDA Forest Service or the original developers. It comes without warranty. Verify results independently before scientific, engineering or regulatory use.

[Original software distributor](https://www.fs.usda.gov/biology/nsaec/products-tools.html) · [Validation and limitations](VALIDATION.md) · [Revision history](CHANGELOG.md)

## Technical manual and equation references

- Pitlick, J., Cui, Y. & Wilcock, P. (2009). Manual for computing bed load transport using BAGS (Bedload Assessment for Gravel-bed Streams) software. USDA Forest Service, RMRS-GTR-223. [DOI](<https://doi.org/10.2737/RMRS-GTR-223>)

- Wilcock, P. R. & Crowe, J. C. (2003). Surface-based transport model for mixed-size sediment. Journal of Hydraulic Engineering 129, 120–128. [DOI](<https://doi.org/10.1061/(ASCE)0733-9429(2003)129:2(120)>)

- Parker, G. (1990). Surface-based bedload transport relation for gravel rivers. Journal of Hydraulic Research 28, 417–436. [DOI](<https://doi.org/10.1080/00221689009499058>)

- Parker, G. & Klingeman, P. C. (1982). On why gravel bed streams are paved. Water Resources Research 18, 1409–1423. [DOI](<https://doi.org/10.1029/WR018i005p01409>)

- Parker, G., Klingeman, P. C. & McLean, D. G. (1982). Bedload and size distribution in paved gravel-bed streams. Journal of the Hydraulics Division 108, 544–571. [DOI](<https://doi.org/10.1061/JYCEAJ.0005854>)

- Wilcock, P. R. (2001). Toward a practical method for estimating sediment-transport rates in gravel-bed rivers. Earth Surface Processes and Landforms 26, 1395–1408. [DOI](<https://doi.org/10.1002/esp.301>)

- Bakke, P. D., Basdekas, P. O., Dawdy, D. R. & Klingeman, P. C. (1999). Calibrated Parker-Klingeman model for gravel transport. Journal of Hydraulic Engineering 125, 657–660. [DOI](<https://doi.org/10.1061/(ASCE)0733-9429(1999)125:6(657)>)

## Original BAGS user agreement

> This software is in the public domain, and the recipient may not assert any proprietary rights thereto nor represent it to anyone as other than a Government-produced program.  BAGS is provided “as-is” without warranty of any kind, including, but not limited to, the implied warranties of merchantability and fitness for a particular purpose.  The user assumes all responsibility for the accuracy and suitability of this program for a specific application. In no event will the USDA Forest Service, Johns Hopkins University, the University of Colorado-Boulder, or Stillwater Sciences be liable for any damages, including lost profits, lost savings, or other incidental or consequential damages arising from the use of or the inability to use this program.
