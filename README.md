
# Gaia DR3 Colour–Magnitude Diagram Analysis

An independent computational astrophysics project using real stellar data from **Gaia Data Release 3 (DR3)** to construct and analyse Colour–Magnitude Diagrams (CMDs), investigate stellar populations, and explore potential white dwarf candidates.

## Project Overview

This project explores the distribution and properties of stars using observational data from the European Space Agency's Gaia mission.

A sample of 50,000 Gaia DR3 sources was retrieved and subjected to astrometric and photometric quality filtering, resulting in 47,012 sources for further analysis.

## Research Objectives

- Retrieve and analyse stellar data from Gaia DR3.
- Apply astrometric and photometric quality filters.
- Calculate stellar colour indices, distances and absolute magnitudes.
- Construct and interpret Gaia Colour–Magnitude Diagrams.
- Investigate main-sequence stars and red giant populations.
- Perform a preliminary investigation of potential white dwarf candidates.

## Methodology

1. **Data Acquisition:** Retrieved stellar data using ADQL through the Gaia Archive.
2. **Data Cleaning:** Applied quality criteria, including RUWE, parallax signal-to-noise ratio and photometric flux-over-error thresholds.
3. **Parameter Calculation:** Calculated BP–RP colour indices, distances and absolute G-band magnitudes.
4. **Statistical Analysis:** Examined stellar colour distributions and population statistics.
5. **CMD Construction:** Created scatter and density visualisations.
6. **Population Investigation:** Explored main-sequence, red giant and potential white dwarf regions.

## Visual Results

### 1. Gaia DR3 Colour–Magnitude Diagram (CMD)

The scatter plot illustrates the relationship between stellar colour (BP–RP) and absolute G-band magnitude.

![Gaia CMD Scatter Plot](Gaia_CMD_Scatter.png)

### 2. Stellar Density Distribution

A hexbin density visualisation showing the concentration and distribution of stars across the CMD.

![Gaia CMD Density Plot](Gaia_CMD_Density.png)

### 3. Preliminary Identification of Stellar Populations

Exploratory selection regions used to investigate main-sequence stars, red giants and potential white dwarf candidates.

![Stellar Population Analysis](Gaia_Stellar_Population_Analysis.png)

### 4. Investigation of Potential White Dwarf Candidates

A closer investigation of the potential white dwarf region and a promising candidate.

![White Dwarf Investigation](Gaia_White_Dwarf_Investigation.png)

## Key Results

| Parameter | Result |
|---|---:|
| Initial Gaia DR3 sample | 50,000 |
| Quality-filtered sample | 47,012 |
| Main-sequence selection region | 34,267 |
| Red giant selection region | 3,595 |
| Broader white dwarf candidate selection | 19 |

One promising white dwarf candidate was investigated further. It remains a potential candidate and is not confirmed.

## Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- ADQL
- Gaia Archive
- Google Colab

## Data Source

European Space Agency (ESA) – Gaia Data Release 3

https://gea.esac.esa.int/archive/

## Limitations

- No interstellar extinction correction was applied.
- Stellar population selection regions are approximate and may overlap.
- The white dwarf candidate requires further investigation and independent validation.
- Distances were estimated using inverse parallax.

## Author

**Subhrajyoti Patra**

B.Sc. Physics (Honours with Research) Student  
Ravenshaw University, India

---

*An independently conducted computational astrophysics project.*
