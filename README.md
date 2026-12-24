# ECO346-LAB-FA24-BED-020
## ECO346 Part II lab (Fall 2026, Section A): one change to Assignment 3 and one change to Assignment 4

| | |
|---|---|
| Name / registration number | **Danial Zulfiqar** / **FA24-BED-020** (N = 20) |
| Language | **Python 3** (Jupyter notebook) |
| World change | **W2: another projection** (Robinson, ESRI:54030, beside Equal Earth) |
| District change | **D2: more classes** (seven Fisher–Jenks classes beside the five-class map) |
| Focus country | k = ((20 − 1) mod 217) + 1 = **20**, **Bahrain** (BHR); it has no map unit on the 110m map, so **Pakistan** is used for the area ratio |
| Focus district | k = ((20 − 1) mod 126) + 1 = **20**, **Mardan** (dist_code 120) |
| Data | Read directly from `https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/` (no local copies) |

**How to re-run.** Open [`code/lab_part2.ipynb`](code/lab_part2.ipynb) and choose *Run All* (needs internet; the first cell installs any missing packages). It reproduces every number below and saves the two SVG figures in `figures/`. My earlier work: [Assignment 3](https://github.com/Danial-Zulfiqar/ECO346-A3-FA24-BED-020) and [Assignment 4](https://github.com/Danial-Zulfiqar/ECO346-A4-FA24-BED-020).

---

## Q12. Predictions (entered in the prediction form before the lab figures were drawn)

**W2, Robinson instead of Equal Earth**
- Pakistan (my focus country, Bahrain, has no map unit) will look: **Smaller**
- Africa's share of area in Robinson, compared with Equal Earth, will: **Fall**
- Reason (30 words): Robinson is a compromise, not equal-area: it stretches high-latitude areas while squeezing tropical and subtropical ones. So Pakistan (about 24–37°N) and Africa lose share, while Europe and North America gain.

**D2, seven Fisher–Jenks classes**
- Mardan will be in class: **2**
- Reason (30 words): Seven Fisher–Jenks classes break at 4.73, 10.44, 16.86, 23.87, 31.97, 41.10 and 58.78. Mardan's 10.4% is the top of class 2 (4.7–10.4%), so it sits on the class 2/3 boundary.

---

## Q13. World change W2: the Robinson projection

<p align="center">
  <a href="figures/fig_w2_equal_earth_vs_robinson.svg"><img src="figures/fig_w2_equal_earth_vs_robinson.svg" alt="Solar share of electricity 2023 in Equal Earth beside Robinson, same palette and limits" width="100%"></a>
</p>

*Figure W2. Solar share of electricity generation, 2023 (% of generation), Equal Earth (left) beside Robinson (right). Same sequential palette (YlOrRd) and same color-scale limits (0 to 40.0%) on both maps. Gray = no data. Antarctica omitted. Source: Our World in Data (course repository). Join key: ISO_A3_EH (169 map units with a value, as in Assignment 3).*

**Continent shares of map area, Antarctica excluded (%)**

| Continent | Robinson | Equal Earth | Difference (pp) |
|---|---|---|---|
| Asia | 21.9 | 23.1 | −1.2 |
| Africa | **19.2** | 22.2 | −2.9 |
| North America | 20.9 | 18.1 | +2.8 |
| Europe | **20.7** | 17.1 | +3.6 |
| South America | 11.5 | 13.2 | −1.6 |
| Oceania | 5.7 | 6.3 | −0.6 |
| Seven seas (open ocean) | 0.0 | 0.0 | 0.0 |

**Numbers for the main form**

| Item | Result |
|---|---|
| Africa's share of area in Robinson | **19.2%** |
| Europe's share of area in Robinson | **20.7%** |
| Country used for the ratio | **Pakistan** (Bahrain has no map unit) |
| Pakistan's area in Robinson ÷ area in Equal Earth | **0.91** (793,144 km² ÷ 874,205 km²) |
| Same ratio measured as a share of the whole world map | 0.93 |

**Comparison with my prediction** (76 words)

I was right on both. Pakistan's area in Robinson is 0.91 of its Equal Earth area, and Africa's share falls from 22.2% to 19.2% while Europe's rises from 17.1% to 20.7%. I had not worked out how big Europe's gain is (+3.6 points). Robinson is a compromise projection, not equal-area: it stretches high latitudes and squeezes the tropics. The Chapter 7 idea is that choropleths need an equal-area projection, because readers judge by area (area-size bias).

---

## Q14. District change D2: seven Fisher–Jenks classes

<p align="center">
  <a href="figures/fig_d2_five_vs_seven_classes.svg"><img src="figures/fig_d2_five_vs_seven_classes.svg" alt="Fisher-Jenks map with five classes beside the map with seven classes" width="100%"></a>
</p>

*Figure D2. Share of food-insecure households by district (FIES raw score ≥ 4), 2019–20. Five Fisher–Jenks classes (left, Assignment 4) beside seven classes (right). Gray = not surveyed (Gilgit-Baltistan, Azad Jammu and Kashmir, five Balochistan districts). Black dot = fewer than 50 households. Blue outline = Mardan. Source: PSLM 2019–20 (course repository). Projection: WGS 84 / UTM zone 42N (EPSG:32642).*

| Seven-class break values (upper limit of each class, %) | 4.73, 10.44, 16.86, 23.87, 31.97, 41.10, 58.78 |
|---|---|
| Districts per class (1 to 7) | 18, 37, 30, 25, 11, 3, 2 |
| Five-class break values (Assignment 4) | 7.49, 14.80, 23.03, 31.97, 58.78 |
| **Mardan's class (1–7)** | **2** (share 10.44%, class 2 covers 4.7–10.4%) |
| Mardan's class with five classes | 2 (covers 7.5–14.8%) |

**Comparison with my prediction** (70 words)

I was right: Mardan (10.44%) is in class 2, on the class 2/3 edge. It is the highest value in class 2 (4.7–10.4%); the next district, Kech/Turbat (10.87%), is class 3. Going from five to seven classes splits the old class 2 (44 districts) into 21 and 23 right at Mardan. The Chapter 7 idea: classification is part of the message, and class edges look sharper than the data justify.

---

## Repository contents
```
ECO346-LAB-FA24-BED-020/
├── README.md
├── requirements.txt
├── results.json                          <- all numbers
├── area_shares_by_continent_robinson.csv <- W2 table
├── district_classes_5_vs_7.csv           <- each district's five- and seven-class number
├── code/
│   └── lab_part2.ipynb                   <- notebook with all code and outputs
└── figures/
    ├── fig_w2_equal_earth_vs_robinson.svg
    └── fig_d2_five_vs_seven_classes.svg
```
