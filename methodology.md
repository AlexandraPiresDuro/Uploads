# Methodology

Mathematical formulas and calculation methods for nutrient waste analysis.

**Source:** TEOTIL3 model unless noted otherwise.

**Note:** All coefficient values are defined in `src/analysis/config.py`. TEOTIL3 validation reference values are also in config.py.

---

## Formulas

### Main Equations

**Organic carbon waste (tonnes):**
$$OC_{waste} = Feed_{total} \times C_{feed} \times WasteFactor$$

**Nitrogen waste (tonnes):**
$$N_{waste} = N_{feed} - N_{slaughter} - N_{biomass} - N_{mortality}$$

**Phosphorus waste (tonnes):**
$$P_{waste} = P_{feed} - P_{slaughter} - P_{biomass} - P_{mortality}$$


### Retention and Waste Rates

**Nitrogen retention and waste rates:**

$$N_{retention} = \frac{N_{slaughter} + N_{biomass} + N_{mortality}}{N_{feed}} \times 100$$

$$N_{wasteRate} = \frac{N_{waste}}{N_{feed}} \times 100$$

**Phosphorus retention and waste rates:**

$$P_{retention} = \frac{P_{slaughter} + P_{biomass} + P_{mortality}}{P_{feed}} \times 100$$

$$P_{wasteRate} = \frac{P_{waste}}{P_{feed}} \times 100$$

### Component Calculations

> Note: All coefficients (C, N, P) are expressed as decimals (e.g., 0.0584 for 5.84%).

**Feed consumption:**
$$N_{feed\_consumption} = Feed_{total} \times N_{feed}$$
$$P_{feed\_consumption} = Feed_{total} \times P_{feed}$$

**Slaughter:**
$$N_{slaughter} = Slaughter_{total} \times N_{fish}$$
$$P_{slaughter} = Slaughter_{total} \times P_{fish}$$

**Biomass change:**
$$BiomassChange = Biomass_{Dec(x)} - Biomass_{Dec(x-1)}$$
$$N_{biomass} = BiomassChange \times N_{fish}$$
$$P_{biomass} = BiomassChange \times P_{fish}$$

> **Implementation note:** Biomass change is calculated as December-to-December difference to capture net annual stock change. The 2019 biomass data is used to calculate the 2020 biomass change, but 2019 is not included in the analysis years since the scope is limited to 2020-2024.

**Mortality:**
$$Mortality_{tonnes} = [(salmon_{sea} + trout_{sea}) \times 2.0 + (salmon_{hatchery} + trout_{hatchery}) \times 0.05] \times 1000$$
$$N_{mortality} = Mortality_{tonnes} \times N_{fish}$$
$$P_{mortality} = Mortality_{tonnes} \times P_{fish}$$

> Note: Mortality counts are in millions (e.g., 56 = 56 million fish). Convert to tonnes: multiply by 1,000,000 to get fish count, multiply by weight (kg), then divide by 1,000 to convert kg to tonnes. This simplifies to × 1000.

---

## Mortality Weight Estimates

**Source:** Project-specific estimates based on growth curves

| Phase | Weight (kg) | Uncertainty | Justification |
|-------|-------------|-------------|---------------|
| Sea phase | 2.0 | ±25% | Mortality peaks in first months post-transfer when fish are 0.1-1 kg, with secondary losses throughout grow-out to 5+ kg. The 2.0 kg estimate reflects mortality-weighted average across the production cycle, skewed toward smaller fish due to higher early mortality rates. |
| Hatchery/smolt | 0.05 | ±50% | Represents average weight of fish dying in freshwater hatcheries and smolt facilities. Mortality spans from first feeding fry (~0.2g) through smoltification (~100g), with peak losses in early life stages. The 50g estimate accounts for the size distribution of hatchery mortalities. |

**Why uniform weights for both species?** The same mortality weight (2.0 kg sea phase, 0.05 kg hatchery) is applied to both salmon and rainbow trout because:
1. Salmon represents ~93% of total mortality events, so species-specific weights would have minimal impact
2. Limited species-specific mortality weight data is available

---

## Organic Carbon Waste Factor

**OC Waste Factor = 0.321** (empirical factor from TEOTIL3)

**Derivation:** $0.97 \times 0.30 + 0.03 = 0.321$

Where:
- 0.97 = feed consumed and digested
- 0.30 = fecal carbon production (30% of consumed feed becomes feces)
- 0.03 = feed not consumed (pellets that sink uneaten)

---

## Human Sewage Equivalence

### Calculation Method

**Per-capita sewage output calculated from Statistics Norway (SSB) data:**
- Total national discharge (tonnes) × 1000 ÷ Total population (January 1st each year)
- Calculated for each analysis year (2020-2024)
- Source: SSB Tables 05280 (discharge) and 06913 (population)

### Formula

$$HumanEquivalent_N = \frac{N_{waste} \times 1000}{N_{per\_capita}(year)}$$

$$HumanEquivalent_P = \frac{P_{waste} \times 1000}{P_{per\_capita}(year)}$$

Where:
- $N_{waste}$ and $P_{waste}$ are aquaculture waste in **tonnes**
- $N_{per\_capita}(year)$ = nitrogen per capita (kg/person/year)
- $P_{per\_capita}(year)$ = phosphorus per capita (kg/person/year)
- Multiply by 1000 to convert tonnes to kg for unit consistency

**Unit conversion:**
$$\frac{\text{tonnes} \times 1000 \frac{\text{kg}}{\text{tonne}}}{\frac{\text{kg}}{\text{person} \cdot \text{year}}} = \text{people}$$

---

## References

- TEOTIL3 Model: https://github.com/NIVANorge/teotil3
- Veterinærinstituttet. Fiskehelserapporten: https://www.vetinst.no/rapporter-og-publikasjoner/rapporter/2025/fiskehelserapporten-2024
