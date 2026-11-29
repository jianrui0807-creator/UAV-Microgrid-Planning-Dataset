# Supplementary Dataset: Coordinated Planning of UAV Delivery and Isolated Microgrids Under Extreme Snowstorms

This repository provides the complete system parameters, spatial network data, pre-screened candidate route pool, representative winter meteorological scenarios, and station-wise emergency supply demands supporting the paper:

> **Coordinated Planning of UAV Delivery and Isolated Microgrids Under Extreme Snowstorms**  
> *Jianrui Liu, Tiance Zhang, Gengyin Li, Ming Zhou, and Jianxiao Wang*

For quick browsing without downloading spreadsheets, a typeset summary appendix is directly available in [`Supplementary_Parameters.pdf`](./Supplementary_Parameters.pdf).

---

## 1. Repository Structure

```text
UAV-Microgrid-Planning-Dataset/
├── README.md                              # Dataset documentation and notation guide
├── Supplementary_Parameters.pdf           # Formatted 3-page IEEE supplementary tables (Tables S1–S4)
├── LICENSE                                # CC BY 4.0 license
└── data/
    ├── nodes_and_microgrid_limits.csv     # Coordinates, terrain shading, loads, PV/ESS/port limits & time windows (W, S1–S10)
    ├── hourly_base_load_kw.csv            # 24-hour normalized load shape and nodal electric loads (383.0 kWh/d total)
    ├── candidate_routes_58.csv            # Pre-screened 58 candidate routes (10 direct + 48 two-stop relay routes)
    ├── scenarios_and_demands_8scen.csv    # 8 representative winter scenarios (2014–2023 NASA POWER) & nodal cargo demands
    ├── scenario_demand_by_category.csv    # Category-level supply demands (food, medical/cold-protection, maintenance)
    ├── hourly_weather_profiles_8scen.csv  # 24-hour wind speed/direction, temperature & station-effective PV factors
    └── system_and_uav_parameters.csv      # Complete UAV aerodynamic, recharging, cost & ESS parameters (Eqs. 1–45)
```

---

## 2. Spatial Network & Microgrid Specifications (`nodes_and_microgrid_limits.csv`)

The test system represents a cold-region forest ranger network in Northeast China (`51.26°N–52.53°N`, `120.64°E–121.50°E`), comprising one grid-tied transfer depot (`W`, fixed with at least 2 charging ports) and ten off-grid ranger stations (`S1`–`S10`) located `91.36–142.12 km` from `W`.

| Node | Terrain Class | Dist. to `W` (km) | South Horizon (°) | Winter Shading Loss (%) | $\bar{S}_c^{\mathrm{pv}}$ (kW) | $\bar{S}_c^{\mathrm{ess}}$ (kWh) | $\bar{g}_n$ | Base Load (kWh/d) | Time Window (h) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `W` | Grid-tied depot | 0.00 | 0.0 | 0.00 | — | — | 3 (min 2) | — | `[0, 24]` |
| `S1` | Shaded valley | 141.67 | 19.0 | 36.00 | 28.0 | 180.0 | 3 | 52.0 | `[7, 17]` |
| `S2` | Open ridge | 132.78 | 2.5 | 0.42 | 90.0 | 300.0 | 3 | 48.0 | `[7, 17]` |
| `S3` | Open ridge | 124.19 | 2.0 | 0.42 | 90.0 | 300.0 | 3 | 42.0 | `[8, 17]` |
| `S4` | Open ridge | 118.61 | 2.5 | 0.43 | 80.0 | 300.0 | 3 | 40.0 | `[8, 17]` |
| `S5` | Open ridge | 100.39 | 3.0 | 0.86 | 80.0 | 300.0 | 3 | 38.0 | `[8, 17]` |
| `S6` | Shaded valley | 134.29 | 20.0 | 38.65 | 22.0 | 105.0 | 3 | 32.0 | `[7, 17]` |
| `S7` | Shaded valley | 91.36 | 18.0 | 31.26 | 20.0 | 98.0 | 3 | 30.0 | `[8, 17]` |
| `S8` | Open ridge | 115.81 | 2.5 | 0.42 | 80.0 | 300.0 | 3 | 41.0 | `[8, 17]` |
| `S9` | Open ridge | 142.12 | 2.0 | 0.41 | 90.0 | 300.0 | 3 | 31.0 | `[7, 17]` |
| `S10` | Shaded valley | 114.33 | 19.5 | 36.21 | 20.0 | 95.0 | 3 | 29.0 | `[8, 17]` |

---

## 3. Candidate Route Pool (`candidate_routes_58.csv`)

From the 100 topological routes connecting depot `W` and ranger stations `S1`–`S10` (10 single-station direct routes `W–Sc–W` and 90 two-stop relay routes `W–Sc1–Sc2–W`), screening by calm-air battery energy feasibility, payload capacity ($\bar{m}^{\mathrm{V}} = 100\text{ kg}$), station service windows, and an inter-station relay distance cap ($\le 35\text{ km}$) yields **58 candidate routes (`R01`–`R58`)**:
- **`R01`–`R10` (10 direct routes)**: round-trip distances `182.72–284.24 km`, total route durations $T_r \in \{2, 4\}\text{ h}$.
- **`R11`–`R58` (48 two-stop relay routes)**: total distances `207.70–315.81 km`, total route durations $T_r \in \{3, 4, 5\}\text{ h}$.

*(Evaluating the full 100-route pool changes the optimal annualized objective by less than `0.04%`.)*

---

## 4. Representative Winter Scenarios & Cargo Demands (`scenarios_and_demands_8scen.csv`)

Constructed from **1,512 winter days** (November–March, 2014–2023) retrieved from the NASA POWER hourly meteorological archive via stratified medoid clustering:
- **Scenarios 1–6 (Normal winter operating days, cumulative probability `99.206%`)**: clearness index $K_t \in [0.5886, 1.0258]$, daily mean 80-m wind speed `2.04–5.17 m/s`, total network supply demand **`242.81–293.01 kg/d`**.
- **Scenarios 7–8 (Extreme snowstorm days, cumulative probability `0.794%`)**: severe overcast snowfall ($K_t = 0.1979, 0.2282$), high wind speeds (`5.40, 4.34 m/s`), and surging emergency supply demand (**`349.50 kg/d` and `361.54 kg/d`**).
- **Out-of-sample evaluation (`Section V-D`)**: evaluated over 300 stratified winter days drawn from the 1,512-day historical pool with baseline and stress-multiplied (`1×`–`20×`) snowstorm frequencies.

| Scenario | Regime | Medoid Date | Days | Prob. $p_s$ | $K_t$ | Mean Temp. (°C) | Mean Wind (m/s) | Total Demand (kg/d) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1` | Normal winter | 2018-11-11 | 91 | 0.060185 | 1.0258 | -9.88 | 2.042 | 252.08 |
| `2` | Normal winter | 2014-03-21 | 189 | 0.125000 | 0.9457 | -3.05 | 3.094 | 242.81 |
| `3` | Normal winter | 2019-12-06 | 486 | 0.321429 | 0.9463 | -23.36 | 3.366 | 279.87 |
| `4` | Normal winter | 2020-01-23 | 274 | 0.181217 | 0.9763 | -26.45 | 5.049 | 293.01 |
| `5` | Normal winter | 2015-11-29 | 156 | 0.103175 | 0.5886 | -21.68 | 2.346 | 290.18 |
| `6` | Normal winter | 2019-02-26 | 304 | 0.201058 | 0.9047 | -12.35 | 5.166 | 268.72 |
| `7` | Extreme snowstorm | 2021-03-28 | 9 | 0.005952 | 0.1979 | -3.96 | 5.396 | 349.50 |
| `8` | Extreme snowstorm | 2023-12-03 | 3 | 0.001984 | 0.2282 | -14.74 | 4.341 | 361.54 |

---

## 5. Key UAV Aerodynamic, Recharging & Microgrid Constants (`system_and_uav_parameters.csv`)

- **UAV Platform & Aerodynamics (`Eqs. 11–17`)**: $\bar{N}^{\mathrm{U}} = 5$, $m^{\mathrm{U0}} = 300\text{ kg}$, $\bar{m}^{\mathrm{V}} = 100\text{ kg}$, $v^{\mathrm{U}} = 30\text{ m/s}$, $\rho_a = 1.225\text{ kg/m}^3$, $C_A = 0.25$, $A_U = 0.70\text{ m}^2$, $n_R = 8$, $r_R = 1.10\text{ m}$, $n_B = 3$, $c_B = 0.11\text{ m}$, $\sigma = 0.095$, $\kappa = 1.0$, $g = 9.81\text{ m/s}^2$, $P^{\mathrm{avio}} = 0.50\text{ kW}$, $\eta^{\mathrm{U}} = 0.92$, SOS2 breakpoints $Q_{\mathrm{pwl}} = 4$.
- **UAV Battery & Hub Recharging (`Eqs. 18–23, 31–32`)**: $\bar{E}^{\mathrm{U}} = 28.0\text{ kWh}$, $\underline{E}^{\mathrm{U}} = 2.8\text{ kWh}$, $\bar{E}^{\mathrm{uch}} = 25.2\text{ kWh}$, $P^{\mathrm{ch}} = 20.0\text{ kW}$, $\eta^{\mathrm{ch}} = 0.95$, $W^{\mathrm{dwe}} = 2\text{ h}$, $\bar{g}_n = 3$.
- **Economic & Microgrid ESS (`Eqs. 24–39, Table I`)**: discount rate $r = 8\%$, lifetimes $L^{\mathrm{pv}} = 20\text{ yr}$, $L^{\mathrm{ess}} = 20\text{ yr}$, $L^{\mathrm{ch}} = 15\text{ yr}$, $L^{\mathrm{uav}} = 8\text{ yr}$; $\mu^{\mathrm{ch}} = \mu^{\mathrm{dis}} = 0.30\text{ h}^{-1}$, $\eta^{\mathrm{ess,ch}} = \eta^{\mathrm{ess,dis}} = 0.95$, $\mathrm{SOC}_{\min} = 0.20$, $\mathrm{SOC}_{\max} = 0.95$, $\mathrm{SOC}_0 = 0.80$ (snowstorm terminal autonomy floor `0.56`).

---

## 6. Citation

```bibtex
@misc{liu2026uavmicrogrid,
  author       = {Liu, Jianrui and Zhang, Tiance and Li, Gengyin and Zhou, Ming and Wang, Jianxiao},
  title        = {UAV-Microgrid-Planning-Dataset},
  year         = {2026},
  howpublished = {[Online]. Available: https://github.com/jianrui0807-creator/UAV-Microgrid-Planning-Dataset}
}
```

## License

This dataset is released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE) license.
