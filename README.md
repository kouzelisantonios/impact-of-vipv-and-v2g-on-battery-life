# Analysis of Vehicle-Integrated Photovoltaics and Vehicle-to-Grid on Electric Vehicle Battery Life

**Antonios Kouzelis**¹, Koen Linders¹, Soumya Bandyopadhyay², Gautham Ram Chandra Mouli¹

¹ Delft University of Technology, Delft, The Netherlands · ² Lightyear, Helmond, The Netherlands

*Journal of Power Sources by Elsevier* **631** (2025) 236117 · [doi:10.1016/j.jpowsour.2024.236117](https://doi.org/10.1016/j.jpowsour.2024.236117) · Open access (CC BY 4.0)

[**Read the paper (PDF)**](paper/Kouzelis_2025_J_Power_Sources.pdf)

<p align="center">
  <img src="figures/graphical-abstract.jpg" width="720" alt="Graphical abstract: a solar electric vehicle charging from vehicle-integrated photovoltaics and exchanging power with the grid via vehicle-to-grid">
</p>

---

## Highlights

- Gradual VIPV charging can reduce grid charging frequency by 23%.
- Gradual VIPV charging can reduce calendar ageing by 9% in the first year.
- Cycling for V2G can reduce battery life by 12.5 years for NMC and 3.9 years for LFP.

## Abstract

Electric vehicles (EVs) with vehicle-integrated photovoltaics (VIPV) and vehicle-to-grid (V2G) technology can help address power grid challenges arising from the energy transition. While VIPV and V2G offer widespread benefits, their impact on EV battery life affects their economic viability. Many existing studies examining the impact of VIPV and V2G on EV battery life do not fully capture the complexity of real-world battery usage, often relying on less detailed battery data. This work models and combines detailed and validated EV battery data with validated battery ageing models to determine the impact of VIPV and V2G on EV battery life. First, a validated EV battery simulation model is used to generate realistic, per-second battery data for an EV operating in The Netherlands and Spain. Following this, VIPV power profiles, V2G day-ahead energy trading power profiles, and V2G automatic frequency restoration reserve power profiles are integrated with the battery data. Subsequently, battery datasets for different scenarios are implemented in both NMC and LFP-based semi-empirical ageing models to quantify calendar and cycling ageing capacity loss. The results show that gradual VIPV charging decreases the required annual grid charging frequency by 23% in The Netherlands and 44% in Spain, leading to lower SoC ranges, which can reduce NMC and LFP calendar ageing capacity loss by 9% in both countries. Additional cycling due to V2G day-ahead energy trading can shorten battery life by up to 12.5 years for NMC and up to 3.9 years for LFP. Moreover, the research indicates that ageing models based on tests with regular power profiles may not accurately estimate cycling ageing in power profiles with increased irregularity caused by VIPV and V2G.

**Keywords:** battery ageing · degradation · electric vehicles · solar · vehicle-integrated photovoltaics · vehicle-to-grid · modelling

## 1. Introduction

Li-ion batteries are the most expensive component in electric vehicles (EVs), driving the need for battery longevity. This research examines the impact on battery life of vehicle-integrated photovoltaics (VIPV), which enables EVs to charge from solar energy, and vehicle-to-grid (V2G) technology, which allows EVs to discharge power back to the grid. Fig. 1 shows the energy flows of an EV charging its battery using VIPV and discharging it into the power grid using V2G.

<p align="center">
  <img src="figures/fig1-energy-flows.png" width="620" alt="A solar electric vehicle charging its Li-ion battery from vehicle-integrated photovoltaics and exchanging power with the power grid through a charger via vehicle-to-grid">
</p>
<p align="center"><sub><b>Fig. 1.</b> Illustration of the energy flows of the Lightyear 0 charging its battery using VIPV and discharging it using V2G.</sub></p>

### 1.1 VIPV and V2G
VIPV and V2G can support grid operators in overcoming power grid challenges. EVs that partially charge using VIPV are often designed to be energy-efficient, reducing grid power demand and easing grid congestion [[1](#ref-1)]. EVs with V2G can trade on energy markets and offer grid balancing services to transmission system operators. By discharging and charging the battery, both technologies affect EV battery life and, therefore, their economic viability [[2](#ref-2)].

### 1.2 Li-ion battery ageing and (semi-)empirical ageing models
Battery degradation can be split into calendar ageing, which is always present, and cycling ageing, which results from charging and discharging. A comprehensive review of degradation mechanisms is given in [[3](#ref-3)]. Low and high SoC levels, low and high temperatures, high C-rates and deep discharge cycles accelerate ageing [[4](#ref-4)–[8](#ref-8)]. One of the major contributors to ageing is the Solid Electrolyte Interphase (SEI) layer [[9](#ref-9)], whose formation is accelerated by high SoC and high temperatures [[5](#ref-5), [6](#ref-6), [10](#ref-10), [11](#ref-11)], and during cycling by side reactions such as particle cracking [[12](#ref-12)] and transition metal dissolution [[13](#ref-13)]. Another major mechanism is lithium plating [[14](#ref-14)], which is accelerated by low temperatures, high charging currents and high SoC levels [[4](#ref-4), [15](#ref-15), [16](#ref-16)]. (Semi-)empirical ageing models curve-fit ageing stress factors onto ageing data. They are mathematically simple and intuitive [[4](#ref-4)], but are based on specific operating conditions and cell chemistries, and are not designed for highly irregular power profiles.

### 1.3 Literature review
Only one study was identified on the impact of VIPV on EV battery life. It examined an electric bus [[17](#ref-17)] and considered only the depth of discharge at the end of each day, neglecting minor cycles from gradual solar charging, battery temperature, average SoC and calendar ageing. Researchers generally agree that additional cycling for V2G services is harmful to battery life [[1](#ref-1), [2](#ref-2), [18](#ref-18)–[21](#ref-21)], and a study on the impact of V2G services shows that battery ageing is highly temperature-sensitive and therefore requires precise thermal models [[22](#ref-22)].

<p align="center"><sub><b>Table 1.</b> Literature on the impact of VIPV and V2G on battery ageing, indicating the cathode chemistry, the degradation model used, and whether battery temperature is included.</sub></p>

| Study | Year | Case | Cathode | Model | Temp. |
|---|---|---|---|---|:---:|
| Mallon et al. [[17]](#ref-17) | 2017 | VIPV | LFP | [[18]](#ref-18) | – |
| Zhou et al. [[18]](#ref-18) | 2011 | V2G | LMO | [[23]](#ref-23) | – |
| Wang et al. [[1]](#ref-1) | 2016 | V2G | NMC-LMO | [[24]](#ref-24) | ✓ |
| Dubarry et al. [[19]](#ref-19) | 2017 | V2G | NCA | Meas. | ✓ |
| Uddin et al. [[20]](#ref-20) | 2017 | V2G | NCA | [[20]](#ref-20) | ✓ |
| Steffen et al. [[2]](#ref-2) | 2020 | V2G | NMC | [[5]](#ref-5) | – |
| Schwenk et al. [[22]](#ref-22) | 2023 | V2G | ? | ? | ✓ |

### 1.4 Research contribution
This work integrates detailed, validated per-second EV battery data with semi-empirical ageing models to account for the irregular power profiles generated by VIPV and V2G. The key contributions are:

- **Holistic analysis of VIPV on battery ageing**, covering time, SoC, temperature, voltage, current, C-rate and throughput, and considering both calendar and cycling ageing.
- **Realistic power profile modelling** that combines Lightyear's Vehicle Performance Model (VPM), Lightyear's VIPV SolarSimulator, and V2G modelling using mixed-integer linear programming (MILP).
- **Two battery chemistries (NMC and LFP) and two locations** (Amsterdam, the Netherlands and Madrid, Spain).
- **Insights into VIPV and V2G synergies** and their cumulative impact on battery ageing.

## 2. Modelling methodology

<p align="center">
  <img src="figures/fig2-methodology.png" width="560" alt="Flowchart of the EV battery ageing modelling methodology">
</p>
<p align="center"><sub><b>Fig. 2.</b> Flowchart illustrating the EV battery ageing modelling methodology used in this work.</sub></p>

### 2.1 Simulating EV battery data
- **Lightyear's VPM.** A Simulink model of the Lightyear 0, capturing aerodynamics, rolling resistance, motor characteristics, converters, inverters and thermal systems. It is validated at subsystem level.
- **Battery cells and pack.** TerraE INR 21700 50E NMC cells (5000 mAh nominal), arranged as 10 modules of 34p10s, giving 100 cells in series and 60,086 Wh in total.
- **Mobility and charging.** 19,190 km per year based on CBS and Mobility in Germany data [[25](#ref-25), [26](#ref-26)], with 250 commutes, 50 leisure trips, 13 weekend trips and 2 seasonal trips. Five standard driving cycles, including WLTC and Artemis, were alternately simulated in the VPM. Charging profiles are based on ElaadNL data [[27](#ref-27)], charging to 90% SoC at 11 kW with a charging efficiency of 0.95.
- **VIPV.** Lightyear's SolarSimulator combines ray-traced optical [[28](#ref-28)], thermal and single-diode electrical models with a panel efficiency of 22%, including shading from city buildings.
- **V2G.** MILP optimisation of EPEX SPOT day-ahead (DA) energy trading and Dutch automatic frequency restoration reserve (aFRR) bidding, with SoC retention limits of 50% and 20%.
- **Stress factors.** The power profile *P(t)* yields *SoC(t)*. Temperature *T(t)* follows Newton's law of cooling, with preheating, precooling, active cooling and HVAC power penalties. Voltage *U(t)* is derived from the cell's U<sub>OC</sub>(SoC) curve minus the resistive drop, and current *I(t)*, *C-rate(t)* and throughput *Q(t)* follow from these.

Fig. 3 shows a one-week battery power and SoC profile without VIPV (top) and the same week with VIPV (bottom). The simulation covers regular weekday commuting and leisure trips on Wednesday evenings and the weekend. VIPV charging makes the power profile more irregular and reduces the number of grid charging sessions by 23% in the Netherlands and 44% in Spain. Because the solar panels charge the battery gradually throughout the day, the SoC stays at mid-levels for longer, which is beneficial for calendar ageing.

<p align="center">
  <img src="figures/fig3-vipv-week.png" width="560" alt="One-week battery power and SoC profiles without VIPV (top) and with VIPV (bottom); with VIPV the SoC rises gradually between drives">
</p>
<p align="center"><sub><b>Fig. 3.</b> One-week power profile (left y-axis) and SoC profile (right y-axis), without VIPV (top graph) and with VIPV (bottom graph), illustrating the impact of VIPV on a one-week SoC profile.</sub></p>

The equations used to model the V2G power profiles and the battery stress factors are given below. Equation numbers correspond to those in the paper; equations numbered A.1–A.13 come from the paper's appendix.

#### V2G day-ahead energy trading

DA trading involves forecasting daily VIPV energy production to optimise the balance between EV charging and V2G discharging based on electricity prices. The objective minimises the cost of the energy exchanged with the grid over the optimisation horizon <i>τ</i>:

<p align="center"><img src="figures/equations/eq-1.svg" alt="\text{minimise} \sum_{t}^{\tau} \epsilon_{\mathrm{DA},t} \cdot \left( P_{\mathrm{charge},t} - P_{\mathrm{V2G},t} \right) (1)"></p>

The energy stored in the battery is updated at each time step:

<p align="center"><img src="figures/equations/eq-2.svg" alt="\begin{aligned} E_{\mathrm{stored},t} = {} &amp; E_{\mathrm{start},t-1} \\ &amp; + \left( P_{\mathrm{charge},t-1} \cdot \eta_{\mathrm{charge}} - \frac{P_{\mathrm{V2G},t-1}}{\eta_{\mathrm{charge}}} - P_{\mathrm{drive},t-1} \right) \end{aligned} (2)"></p>

where:

- <i>ϵ</i><sub>DA,<i>t</i></sub> is the electricity price on the DA market in €/kWh,
- <i>P</i><sub>charge,<i>t</i></sub> is the charging power from the grid in kW,
- <i>P</i><sub>V2G,<i>t</i></sub> is the discharging power to the grid in kW,
- <i>E</i><sub>stored,<i>t</i></sub> is the energy stored in the EV's battery in kWh,
- <i>η</i><sub>charge</sub> is the EV's charging efficiency,
- <i>P</i><sub>drive,<i>t</i></sub> is the power used for driving the vehicle in kW.

#### V2G automatic frequency restoration reserve (aFRR)

For aFRR, EVs contribute to grid stability by adjusting their charging speed based on the grid demands of the transmission system operator, through both upward and downward regulation. The aFRR model uses bid and acceptance strategies to manage grid imbalances. The bids for downward and upward regulation are:

<p align="center"><img src="figures/equations/eq-3.svg" alt="B_{\mathrm{down},\tau} = \max\left( \epsilon_{\mathrm{aFRR},t},\ 0 \right) (3)"></p>

<p align="center"><img src="figures/equations/eq-4.svg" alt="B_{\mathrm{up},\tau} = \epsilon_{\mathrm{aFRR},t} (4)"></p>

where <i>ϵ</i><sub>aFRR,<i>t</i></sub> is the aFRR tariff. <i>B</i><sub>down,<i>τ</i></sub> ensures that bids for downward regulation are only placed when economically favourable, while <i>B</i><sub>up,<i>τ</i></sub> sets the bid for upward regulation based on the current aFRR tariff.

SoC retention limits of 50% and 20% balance V2G participation with the need for sufficient driving range, so that the EV keeps enough energy for emergency driving needs while maximising its grid services potential.

Fig. 4 shows a one-week battery power and SoC profile without V2G (top) and with V2G day-ahead energy trading with a 50% SoC retention strategy (bottom).

<p align="center">
  <img src="figures/fig4-v2g-week.png" width="560" alt="One-week battery power and SoC profiles without V2G (top) and with V2G day-ahead trading (bottom); with V2G the SoC drops when power is sold to the grid">
</p>
<p align="center"><sub><b>Fig. 4.</b> One-week power profile (left y-axis) and SoC profile (right y-axis), without V2G (top graph) and with V2G (bottom graph), illustrating the impact of V2G on a one-week SoC profile.</sub></p>

#### P(t) and SoC(t)

The battery energy storage profile <i>E</i><sub>batt</sub>(<i>t</i>) is calculated by subtracting the integral of the power profile <i>P</i>(<i>t</i>) from the initial battery capacity. In the power profile, positive values correspond to the power output required to drive the vehicle and power auxiliaries, and negative values correspond to power input from grid charging and regenerative braking.

<p align="center"><img src="figures/equations/eq-5.svg" alt="E_{\mathrm{batt}}(t) = E_{\mathrm{batt}}(t=0) - \int P(t)\, dt (5)"></p>

The SoC profile follows from dividing the stored battery energy by the full battery capacity <i>E</i><sub>batt</sub><sup>full</sup>, which equals 60 kWh at <i>t</i> = 0 and slightly decreases over time due to battery capacity degradation.

<p align="center"><img src="figures/equations/eq-6.svg" alt="SoC(t) = \frac{E_{\mathrm{batt}}(t)}{E_{\mathrm{batt}}^{\mathrm{full}}} (6)"></p>

Fig. 5 shows four one-year SoC profiles and the impact of VIPV and V2G on cycling frequency relative to the base scenario. Compared with the base scenario (a), the VIPV<sub>NL</sub> scenario (b) shows a reduced grid charging frequency and more small variations. The V2G<sub>DA</sub> scenario with a 20% SoC retention limit (c) and the V2G<sub>aFRR</sub> scenario with a 50% SoC retention limit (d) show a significant increase in charging and discharging frequency caused by additional cycling for V2G services.

<p align="center">
  <img src="figures/fig5-year-soc.png" width="620" alt="One-year SoC profiles for the base case, VIPV case, V2G day-ahead with 20% SoC limit and V2G aFRR with 50% SoC limit">
</p>
<p align="center"><sub><b>Fig. 5.</b> One-year SoC profiles for the base (a), VIPV<sub>NL</sub> (b), V2G<sub>DA</sub> 20% SoC (c) and V2G<sub>aFRR</sub> 50% SoC (d) scenarios, illustrating the impact of VIPV and V2G on a one-year SoC profile.</sub></p>

#### T(t)

The heat transfer rate for battery cooling, preconditioning and active cooling is modelled using Newton's law of cooling:

<p align="center"><img src="figures/equations/eq-7.svg" alt="\frac{dT}{dt} = -\frac{h}{c} \cdot A \cdot \left( T_{\mathrm{amb}} - T_{\mathrm{batt}} \right) (7)"></p>

where:

- <i>h</i> is the heat transfer coefficient, assumed to be 10 W/(m² K) at the bottom side of the battery pack and 5 W/(m² K) at the cabin side,
- <i>c</i> is the battery pack's heat capacity; the cells, enclosure and coolant have a total heat capacity of 380 kJ/K,
- <i>A</i> is the battery pack's surface area, 2.88 m²,
- <i>T</i><sub>amb</sub> is the ambient temperature,
- <i>T</i><sub>batt</sub> is the initial temperature of the battery pack.

Managing the battery temperature with the high-voltage air conditioning (HVAC) system demands power from the battery. This is included as a power penalty in the modelled power profile until the battery reaches the desired temperature. The energy required is:

<p align="center"><img src="figures/equations/eq-8.svg" alt="E_{\mathrm{req}}^{\mathrm{HVAC}} = \frac{\Delta T \cdot c}{3600 \cdot COP} (8)"></p>

where <i>E</i><sub>req</sub><sup>HVAC</sup> is the energy required for the HVAC system to manage the battery temperature, Δ<i>T</i> is the temperature difference, <i>c</i> is the sum of the heat capacities of the battery pack components, and <i>COP</i> is the coefficient of performance, which is a function of temperature. The energy requirement is distributed evenly over the time needed to reach the desired battery temperature.

The temperature model covers the decrease to ambient temperature during parking, preheating to 5 °C on January mornings and evenings, precooling to 25 °C, active cooling at 35 °C, and the temperature increase during driving and charging. The battery temperature increase during driving is assumed to be 2.58 °C per hour, based on VPM simulation analyses, and the same rate is assumed during charging.

#### U(t)

The voltage profile is derived from the SoC profile and the cell-specific <i>U</i><sub><i>OC</i></sub>(<i>SoC</i>) curve, which ranges from 2.8 V to 4.15 V. The average voltage of the battery cells is:

<p align="center"><img src="figures/equations/eq-9.svg" alt="U_{\mathrm{cell}}(t) = U_{OC}\big(SoC(t)\big) - \Delta U_{\mathrm{cell}}(t) (9)"></p>

with the voltage drop over the cell's resistance:

<p align="center"><img src="figures/equations/eq-10.svg" alt="\Delta U_{\mathrm{cell}}(t) = R_{\mathrm{cell}}(t) \cdot I_{\mathrm{cell}}(t) (10)"></p>

where:

- <i>U</i><sub>cell</sub>(<i>t</i>) is the average voltage of the battery cells in the pack,
- <i>U</i><sub><i>OC</i></sub>(<i>SoC</i>(<i>t</i>)) is the open-circuit voltage, the difference in electrical potential between the two electrodes of the cell when no current is applied,
- Δ<i>U</i><sub>cell</sub>(<i>t</i>) is the voltage drop over the cell's resistance,
- <i>R</i><sub>cell</sub>(<i>t</i>) is the cell's resistance, which depends on the cell's SoC and temperature,
- <i>I</i><sub>cell</sub>(<i>t</i>) is the average current through the cell.

#### I(t)

The average cell current in amperes is calculated by dividing the battery pack's total power output <i>P</i><sub>pack</sub>(<i>t</i>) by the number of cells in series and the cell voltage:

<p align="center"><img src="figures/equations/eq-11.svg" alt="I_{\mathrm{cell}}(t) = \frac{P_{\mathrm{pack}}(t)}{N_{\mathrm{cells}}^{\mathrm{series}} \cdot U_{\mathrm{cell}}(t)} (11)"></p>

where <i>N</i><sub>cells</sub><sup>series</sup> is the number of cells in series, 100 in total, which add up to the pack's total operating voltage.

#### C-rate(t)

The C-rate profile is calculated for each second by dividing the absolute average cell current in amperes by the nominal cell capacity <i>I</i><sub>cell</sub> in amperes:

<p align="center"><img src="figures/equations/eq-12.svg" alt="C\text{-}rate(t) = \frac{\left| I_{\mathrm{cell}}(t) \right|}{I_{\mathrm{cell}}} (12)"></p>

#### Q(t)

In this work, throughput is defined as the energy discharged by the battery. It is determined for each second by dividing the current at that second by 3600:

<p align="center"><img src="figures/equations/eq-13.svg" alt="Q_{\mathrm{pack}}(t) = \frac{I_{\mathrm{cell}}(t) \cdot N_{\mathrm{cells}}^{\mathrm{parallel}}}{3600} (13)"></p>

where <i>Q</i><sub>pack</sub>(<i>t</i>) is the battery pack's total throughput and <i>N</i><sub>cells</sub><sup>parallel</sup> is the number of cells in parallel, 34 in total, which add up to the pack's total operating current. The throughput per cycle is the cumulative discharged capacity between the start and end of each partial discharge cycle.

### 2.2 Battery cycle counting
Partial cycles are identified with the power profile cycle counting method, as an alternative to rainflow cycle counting based on the SoC profile [[5](#ref-5), [29](#ref-29)]. The start and end of each partial charge or discharge cycle are marked by the moments when the power profile crosses zero (P = 0 W).

The number of full equivalent cycles <i>n</i><sub>cycles</sub> is determined by dividing the cell's cumulative discharged capacity by the cell's full capacity:

<p align="center"><img src="figures/equations/eq-14.svg" alt="n_{\mathrm{cycles}} = \frac{E_{\mathrm{discharged}}^{\mathrm{cumulative}}}{E_{\mathrm{cell}}^{\mathrm{full}}} (14)"></p>

### 2.3 Use case scenarios
The base case was merged with VIPV and V2G battery data to create eight datasets: Base, VIPV<sub>NL</sub>, VIPV<sub>ESP</sub>, VIPV<sub>NL</sub> & V2G<sub>DA</sub> (50% SoC), V2G<sub>DA</sub> (50% and 20% SoC) and V2G<sub>aFRR</sub> (50% and 20% SoC). VIPV generation uses PVGIS typical meteorological year data for 2010–2022.

### 2.4 Semi-empirical battery ageing models
- **NMC ageing model (NMC-AM)**, by Schmalstieg et al. [[5](#ref-5)] It is based on accelerated ageing tests of 60 Sanyo UR18650E cells. Calendar ageing scales with *t*<sup>0.75</sup> and depends on voltage and temperature. Cycling ageing scales with √Ah and depends on RMS voltage and cycle depth.
- **LFP ageing model (LFP-AM)**, by Schimpe et al. [[30](#ref-30)] It is based on Sony US26650FTC1 cells. Calendar ageing scales with √*t* and depends on temperature and anode potential. Cycling ageing is split into high-temperature, low-temperature and low-temperature/high-SoC mechanisms.

Both implementations were validated against the original authors' measurements. For example, NMC-AM showed a maximum deviation of 0.2% after six months.

#### NMC ageing model

To develop NMC-AM, researchers from RWTH Aachen used accelerated ageing tests on 60 Sanyo UR18650E round Panasonic NMC (1:1:1) cells, with a nominal capacity of 2.15 Ah, a maximum C-rate of 3C and a specific energy of 162 Wh/kg [[5](#ref-5)]. The capacity decrease and resistance increase due to calendar ageing are:

<p align="center"><img src="figures/equations/eq-A1.svg" alt="Q_{\mathrm{I}}^{\mathrm{calendar}} = 1 - \alpha_{\mathrm{I}}^{\mathrm{Q}} \cdot t^{0.75} (A.1)"></p>

<p align="center"><img src="figures/equations/eq-A2.svg" alt="R_{\mathrm{I}}^{\mathrm{calendar}} = 1 + \alpha_{\mathrm{I}}^{\mathrm{R}} \cdot t^{0.75} (A.2)"></p>

with

<p align="center"><img src="figures/equations/eq-A3.svg" alt="\alpha_{\mathrm{I}}^{\mathrm{Q}} = (7.543 \cdot V - 23.75) \cdot 10^{6} \cdot \exp\left( -\frac{6976}{T} \right) (A.3)"></p>

<p align="center"><img src="figures/equations/eq-A4.svg" alt="\alpha_{\mathrm{I}}^{\mathrm{R}} = (5.270 \cdot V - 16.32) \cdot 10^{5} \cdot \exp\left( -\frac{5986}{T} \right) (A.4)"></p>

where <i>Q</i><sub>I</sub><sup>calendar</sup> is the battery's normalised storage capacity, <i>R</i><sub>I</sub><sup>calendar</sup> is the battery's normalised resistance, <i>t</i> is time in days, <i>T</i> is the absolute temperature of the battery in kelvin, and <i>V</i> is the voltage of the battery cell. The <i>t</i><sup>0.75</sup> term indicates that calendar ageing slows down over time, in line with the slowing growth of the SEI layer [[4](#ref-4)]. The calendar ageing stress factors are therefore time, temperature and voltage.

The capacity decrease and resistance increase due to cycling ageing are:

<p align="center"><img src="figures/equations/eq-A5.svg" alt="Q_{\mathrm{I}}^{\mathrm{cycling}} = 1 - \beta_{\mathrm{I}}^{\mathrm{Q}} \cdot \sqrt{Ah} (A.5)"></p>

<p align="center"><img src="figures/equations/eq-A6.svg" alt="R_{\mathrm{I}}^{\mathrm{cycling}} = 1 + \beta_{\mathrm{I}}^{\mathrm{R}} \cdot Ah (A.6)"></p>

with

<p align="center"><img src="figures/equations/eq-A7.svg" alt="\begin{aligned} \beta_{\mathrm{I}}^{\mathrm{Q}} = {} &amp; 7.348 \cdot 10^{-3} \cdot (\bar{V} - 3.667)^2 \\ &amp; + 7.600 \cdot 10^{-4} + 4.081 \cdot 10^{-3} \cdot \Delta DoD \end{aligned} (A.7)"></p>

<p align="center"><img src="figures/equations/eq-A8.svg" alt="\begin{aligned} \beta_{\mathrm{I}}^{\mathrm{R}} = {} &amp; 2.153 \cdot 10^{-4} \cdot (\bar{V} - 3.725)^2 \\ &amp; - 1.521 \cdot 10^{-5} + 2.798 \cdot 10^{-4} \cdot \Delta DoD \end{aligned} (A.8)"></p>

where <i>V̄</i> describes the dependency on the root mean square voltage of the cycle and Δ<i>DoD</i> describes the cycle depth. The √<i>Ah</i> term of Eq. (A.5) indicates that the cycling ageing capacity loss slows down with throughput or number of cycles. The <i>Ah</i> term of Eq. (A.6) indicates that the cycling ageing resistance increases linearly with the number of cycles. The cycling ageing stress factors are therefore voltage, DoD and throughput. Only the capacity loss equations are used in this work.

Schmalstieg et al. [[5](#ref-5)] assumed that cycling ageing has little to no temperature dependency, which they validated using verification tests with irregular power profiles.

According to NMC-AM, calendar and cycling ageing can be superpositioned to determine total ageing. This results in two equations that describe the capacity decrease and the resistance increase:

<p align="center"><img src="figures/equations/eq-15.svg" alt="Q_{\mathrm{I}}^{\mathrm{total}} = 1 - \alpha_{\mathrm{I}}^{\mathrm{Q}} \cdot t^{0.75} - \beta_{\mathrm{I}}^{\mathrm{Q}} \cdot \sqrt{Ah} (15)"></p>

<p align="center"><img src="figures/equations/eq-16.svg" alt="R_{\mathrm{I}}^{\mathrm{total}} = 1 + \alpha_{\mathrm{I}}^{\mathrm{R}} \cdot t^{0.75} + \beta_{\mathrm{I}}^{\mathrm{R}} \cdot Ah (16)"></p>

where <i>t</i> is time in days and <i>Ah</i> is the throughput delivered.

Calendar ageing capacity loss is computed on a per-second basis and aggregated to track the total calendar ageing capacity loss over time. Cycling ageing capacity loss is assessed for each partial cycle, with the losses of all partial cycles added sequentially in chronological order.

#### LFP ageing model

To develop LFP-AM, researchers performed accelerated ageing tests over 234 days on commercial 26650-format Sony US26650FTC1 LFP cells, with a nominal capacity of 3.0 Ah and a nominal voltage of 3.2 V [[30](#ref-30)].

The capacity loss due to cycling ageing consists of three sub-equations [[30](#ref-30)]:

<p align="center"><img src="figures/equations/eq-17.svg" alt="Q_{\mathrm{II}}^{\mathrm{cycling}} = Q_{\mathrm{high\,T}}^{\mathrm{cycling}} + Q_{\mathrm{low\,T}}^{\mathrm{cycling}} + Q_{\mathrm{low\,T},\,SoC \geq 82\%}^{\mathrm{cycling}} (17)"></p>

with

<p align="center"><img src="figures/equations/eq-18.svg" alt="Q_{\mathrm{high\,T}}^{\mathrm{cycling}} = k_{\mathrm{cyc,\,high\,T}} \cdot \sqrt{Ah_{\mathrm{total}}} (18)"></p>

<p align="center"><img src="figures/equations/eq-19.svg" alt="Q_{\mathrm{low\,T}}^{\mathrm{cycling}} = k_{\mathrm{cyc,\,low\,T}} \cdot \sqrt{Ah_{\mathrm{charge}}} (19)"></p>

<p align="center"><img src="figures/equations/eq-20.svg" alt="Q_{\mathrm{low\,T},\,SoC \geq 82\%}^{\mathrm{cycling}} = k_{\mathrm{cyc,\,low\,T},\,SoC \geq 82\%} \cdot Ah_{\mathrm{charge}} (20)"></p>

Eq. (18) describes cycling ageing at high temperatures, Eq. (19) cycling ageing at low temperatures for all SoC values, and Eq. (20) cycling ageing at low temperatures and high SoC values, giving an extra cycling ageing weight to higher-SoC cycles. The high-temperature mechanism occurs during both charging and discharging, so it depends on the total throughput <i>Ah</i><sub>total</sub> (the sum of charge and discharge throughput). The low-temperature mechanisms occur only during charging, so they depend on the charge throughput <i>Ah</i><sub>charge</sub>.

The reference parameters of the cycling ageing equations, Eqs. (17)–(20), are calculated using:

<p align="center"><img src="figures/equations/eq-A11.svg" alt="\begin{aligned} k_{\mathrm{cyc,\,high\,T}} = {} &amp; k_{\mathrm{cyc,\,high\,T,\,ref}} \\ &amp; \cdot \exp\left[ \frac{-E_{\mathrm{a,\,cyc,\,high\,T}}}{R_g} \left( \frac{1}{T} - \frac{1}{T_{\mathrm{ref}}} \right) \right] \end{aligned} (A.11)"></p>

<p align="center"><img src="figures/equations/eq-A12.svg" alt="\begin{aligned} k_{\mathrm{cyc,\,low\,T}} = {} &amp; k_{\mathrm{cyc,\,low\,T,\,ref}} \\ &amp; \cdot \exp\left[ \frac{-E_{\mathrm{a,\,cyc,\,low\,T}}}{R_g} \left( \frac{1}{T} - \frac{1}{T_{\mathrm{ref}}} \right) \right] \end{aligned} (A.12)"></p>

<p align="center"><img src="figures/equations/eq-A13.svg" alt="\begin{aligned} k_{\mathrm{cyc,\,low\,T},\,SoC \geq 82\%} = {} &amp; k_{\mathrm{cyc,\,low\,T},\,SoC \geq 82\%,\,\mathrm{ref}} \\ &amp; \cdot \exp\left[ \frac{-E_{\mathrm{a,\,cyc,\,low\,T},\,SoC \geq 82\%}}{R_g} \left( \frac{1}{T} - \frac{1}{T_{\mathrm{ref}}} \right) \right] \\ &amp; \cdot \exp\left[ \beta_{\mathrm{cyc,\,low\,T},\,SoC \geq 82\%} \cdot \frac{I_{\mathrm{charge}} - I_{\mathrm{charge,\,ref}}}{C_0} \right] \\ &amp; \cdot \left( \frac{\operatorname{sgn}(SoC - SoC_{\mathrm{ref}}) + 1}{2} \right) \end{aligned} (A.13)"></p>

where the reference parameters are set at <i>T</i><sub>ref</sub> = 298.15 K, with:

- <i>k</i><sub>cyc, high T, ref</sub> = 1.456 · 10<sup>−4</sup> Ah<sup>−0.5</sup>,
- <i>k</i><sub>cyc, low T, ref</sub> = 4.009 · 10<sup>−4</sup> Ah<sup>−0.5</sup>,
- <i>k</i><sub>cyc, low T, <i>SoC</i> ≥ 82%, ref</sub> = 2.031 · 10<sup>−6</sup> Ah<sup>−1</sup>.

The temperature dependence is implemented through the Arrhenius equation, with activation energies <i>E</i><sub>a, cyc, high T</sub> = 32,699 J/mol, <i>E</i><sub>a, cyc, low T</sub> = 55,546 J/mol and <i>E</i><sub>a, cyc, low T, <i>SoC</i> ≥ 82%</sub> = 2.3 · 10<sup>5</sup> J/mol. Furthermore, <i>I</i><sub>charge</sub> is the charging current, <i>I</i><sub>charge, ref</sub> = 3 A, <i>C</i><sub>0</sub> is the nominal cell capacity, <i>β</i><sub>cyc, low T, <i>SoC</i> ≥ 82%</sub> = 7.8 h and <i>SoC</i><sub>ref</sub> = 82%. Because of the sign function (sgn), the last factor equals 1 above 82% SoC and 0 below it, so this mechanism only contributes when the SoC exceeds 82%.

The capacity decrease due to calendar ageing is [[30](#ref-30)]:

<p align="center"><img src="figures/equations/eq-21.svg" alt="Q_{\mathrm{II}}^{\mathrm{calendar}} = k_{\mathrm{cal}} \cdot \sqrt{t} (21)"></p>

where <i>k</i><sub>cal</sub> is determined using:

<p align="center"><img src="figures/equations/eq-22.svg" alt="\begin{aligned} k_{\mathrm{cal}} = {} &amp; k_{\mathrm{cal,\,ref}} \cdot \exp\left[ \frac{-E_{\mathrm{a,\,cal}}}{R_g} \left( \frac{1}{T} - \frac{1}{T_{\mathrm{ref}}} \right) \right] \\ &amp; \cdot \left( \exp\left[ \frac{\alpha \cdot F}{R_g} \left( \frac{U_{\mathrm{a,\,ref}} - U_{\mathrm{a}}(SoC)}{T_{\mathrm{ref}}} \right) \right] + k_0 \right) \end{aligned} (22)"></p>

where:

- <i>k</i><sub>cal, ref</sub> is the calendar reference stress factor, 3.694 · 10<sup>−4</sup> h<sup>−0.5</sup>,
- <i>E</i><sub>a, cal</sub> is the activation energy, 20,592 J/mol,
- <i>T</i><sub>ref</sub> is the reference temperature, 298.15 K,
- <i>R</i><sub><i>g</i></sub> is the universal gas constant, 8.314 J/(mol K),
- <i>F</i> is the Faraday constant, 96,485 C/mol,
- <i>U</i><sub>a, ref</sub> is the reference anode potential, <i>U</i><sub>a</sub>(<i>SoC</i> = 50%) = 0.123 V,
- <i>U</i><sub>a</sub>(<i>SoC</i>) is the anode open-circuit potential, given by Eqs. (A.9)–(A.10) below,
- <i>T</i> is the battery temperature in kelvin,
- <i>α</i> and <i>k</i><sub>0</sub> are fitting parameters, 0.384 and 0.142.

The anode stoichiometry is calculated as a function of SoC through linear interpolation between 0% and 100% SoC, as given by Safari and Delacourt [[31](#ref-31)] and used by Käbitz et al. [[32](#ref-32)]:

<p align="center"><img src="figures/equations/eq-A9.svg" alt="\begin{aligned} x_{\mathrm{a}}(SoC) = {} &amp; x_{\mathrm{a}}(SoC = 0\%) \\ &amp; + SoC \cdot \left[ x_{\mathrm{a}}(SoC = 100\%) - x_{\mathrm{a}}(SoC = 0\%) \right] \end{aligned} (A.9)"></p>

where the degree of lithiation at 0% and 100% SoC is derived by fitting the half-cell open-circuit potentials of both electrodes (anode Li-C and cathode LiFePO<sub>4</sub>) to full-cell open-circuit potential data. The anode stoichiometry is then used to determine the open-circuit potential of the anode:

<p align="center"><img src="figures/equations/eq-A10.svg" alt="\begin{aligned} U_{\mathrm{a}}(x_{\mathrm{a}}) = {} &amp; 0.6379 + 0.5416 \cdot \exp(-305.5309 \cdot x_{\mathrm{a}}) \\ &amp; + 0.044 \cdot \tanh\left( -\frac{x_{\mathrm{a}} - 0.1958}{0.1088} \right) \\ &amp; - 0.1978 \cdot \tanh\left( \frac{x_{\mathrm{a}} - 1.0571}{0.0854} \right) \\ &amp; - 0.6875 \cdot \tanh\left( \frac{x_{\mathrm{a}} + 0.0117}{0.0529} \right) \\ &amp; - 0.0175 \cdot \tanh\left( \frac{x_{\mathrm{a}} - 0.5692}{0.0875} \right) \end{aligned} (A.10)"></p>

where <i>U</i><sub>a</sub> is the anode open-circuit potential and <i>x</i><sub>a</sub> is the degree of lithiation, taken from Safari and Delacourt [[31](#ref-31)].

The first exponential term describes the temperature dependence through the Arrhenius equation, and the second describes the dependence on the anode potential, and thereby on SoC.

Calendar ageing capacity loss is determined by scaling up the modelled per-second data to per-hour data and accumulating the loss over time. Cycling ageing capacity loss is determined per partial cycle and accumulated over charge throughput and total throughput.

## 3. Modelling results

<p align="center">
  <img src="figures/table3-results.png" width="820" alt="Table 3: one-year capacity loss for each scenario according to the NMC and LFP ageing models">
</p>

<table>
  <tr>
    <td width="50%"><img src="figures/fig7-base-scenario.png" alt="Base scenario one-year SoC, temperature and capacity loss"></td>
    <td width="50%"><img src="figures/fig9-degradation-comparison.png" alt="Capacity loss over one year for the base, VIPV and V2G day-ahead scenarios"></td>
  </tr>
  <tr>
    <td><sub><b>Fig. 7.</b> Base scenario: one-year SoC, temperature and Q<sub>loss</sub> profiles for an NMC battery determined using NMC-AM.</sub></td>
    <td><sub><b>Fig. 9.</b> Comparison between three scenarios showing the differences in degradation speed.</sub></td>
  </tr>
</table>

Fig. 7 shows the one-year profiles for the base scenario. The seasonal effect of temperature causes the wavy capacity loss pattern over the year [[9](#ref-9)]. The loss of lithium inventory due to SEI formation is most significant during the first few hundred cycles, after which it decelerates [[33](#ref-33)], so first-year ageing may be more prominent than in later years.

### Impact of VIPV on calendar ageing
Gradual VIPV charging reduces the required grid charging frequency. The average annual SoC is 9% lower in the Netherlands and 16% lower in Spain. NMC-AM suggests VIPV can reduce one-year calendar ageing capacity loss by 8% in the Netherlands and 9% in Spain. LFP-AM suggests reductions of 4% and 10%, respectively, owing to the higher solar irradiance in Spain.

### Impact of VIPV on cycling ageing
VIPV reduces the average cycle depth by 22% in the Netherlands and 28% in Spain, and lowers annual throughput by 26 kWh. A decrease in cycle depth is beneficial for battery cycling life [[5](#ref-5), [7](#ref-7), [34](#ref-34), [35](#ref-35)]. Both ageing models nevertheless estimate a slight increase in cycling ageing. This is because frequent transitions between charging and discharging increase the count of shallow partial cycles, which the models interpret as increased cycling stress.

### Impact of V2G on calendar ageing
V2G aFRR can increase one-year calendar ageing capacity loss by up to 17% (NMC-AM) and 16% (LFP-AM), due to a 22% increase in average SoC. With a 20% instead of a 50% SoC retention limit, calendar ageing is relatively reduced by 5%. This shows that a controlled V2G strategy that lowers the average SoC can reduce calendar ageing.

### Impact of V2G on cycling ageing
V2G day-ahead energy trading with a 20% SoC retention limit increases throughput by 126%. According to NMC-AM, this raises one-year cycling ageing by up to 214%, which would shorten battery life by up to 12.5 years. According to LFP-AM, it raises cycling ageing by 45%, shortening battery life by 3.9 years. V2G shortening battery life much less for LFP than for NMC is often observed in V2G degradation studies [[36](#ref-36)–[38](#ref-38)], although the comparison is hard to make here because the two models use different cell capacities.

## 4. Conclusion
VIPV decreases the need for grid charging, leading to a lower average SoC and reduced calendar ageing capacity loss, which supports incentivising VIPV integration in EVs. V2G, particularly when deployed for DA energy trading, can increase cycling ageing, while the higher SoC levels needed for reliable grid support increase calendar ageing. This illustrates the trade-off between grid benefits and battery longevity. As the ageing models estimated increased cycling ageing despite lower cycle depth and throughput with VIPV, future work should refine (semi-)empirical ageing models for highly irregular power profiles, apply machine-learning-based ageing models, or conduct extensive empirical cycling ageing tests.

## References

<a id="ref-1"></a>[1] D. Wang, J. Coignard, T. Zeng, C. Zhang, S. Saxena, Quantifying electric vehicle battery degradation from driving vs. vehicle-to-grid services, *J. Power Sources* 332 (2016) 193–203. [doi:10.1016/j.jpowsour.2016.09.116](https://doi.org/10.1016/j.jpowsour.2016.09.116)<br>
<a id="ref-2"></a>[2] T. Steffen, A. Fly, W. Mitchell, Optimal electric vehicle charging considering the effects of a financial incentive on battery ageing, *Energies* 13 (2020). [doi:10.3390/en13184742](https://doi.org/10.3390/en13184742)<br>
<a id="ref-3"></a>[3] J.S. Edge, et al., Lithium ion battery degradation: what you need to know, *Phys. Chem. Chem. Phys.* 23 (14) (2021) 8200–8221. [doi:10.1039/D1CP00359C](https://doi.org/10.1039/D1CP00359C)<br>
<a id="ref-4"></a>[4] W. Vermeer, G.R.C. Mouli, P. Bauer, A comprehensive review on the characteristics and modelling of lithium-ion battery ageing, *IEEE Trans. Transp. Electr.* (2022). [doi:10.1109/TTE.2021.3138357](https://doi.org/10.1109/TTE.2021.3138357)<br>
<a id="ref-5"></a>[5] J. Schmalstieg, et al., Calendar and cycle life study of Li(NiMnCo)O<sub>2</sub>-based 18650 lithium-ion batteries, *J. Power Sources* 248 (2014) 839–851. [doi:10.1016/j.jpowsour.2013.09.143](https://doi.org/10.1016/j.jpowsour.2013.09.143)<br>
<a id="ref-6"></a>[6] J. Vetter, et al., Ageing mechanisms in lithium-ion batteries, *J. Power Sources* 147 (2005) 269–281. [doi:10.1016/j.jpowsour.2005.01.006](https://doi.org/10.1016/j.jpowsour.2005.01.006)<br>
<a id="ref-7"></a>[7] J. de Hoog, et al., Combined cycling and calendar capacity fade modeling of a Nickel-Manganese-Cobalt Oxide Cell with real-life profile validation, *Appl. Energy* 200 (2017) 47–61. [doi:10.1016/j.apenergy.2017.05.018](https://doi.org/10.1016/j.apenergy.2017.05.018)<br>
<a id="ref-8"></a>[8] M. Nie, D. Chalasani, D.P. Abraham, Y. Chen, A. Bose, B.L. Lucht, The degradation behavior of LiFePO<sub>4</sub>/C batteries during long-term calendar aging, *J. Phys. Chem. C* 117 (3) (2013) 1257–1267. [doi:10.1021/jp3118055](https://doi.org/10.1021/jp3118055)<br>
<a id="ref-9"></a>[9] S.J. An, J. Li, C. Daniel, D. Mohanty, S. Nagpure, D.L. Wood, The state of understanding of the lithium-ion-battery graphite solid electrolyte interphase (SEI) and its relationship to formation cycling, *Carbon* 105 (2016) 52–76. [doi:10.1016/j.carbon.2016.04.008](https://doi.org/10.1016/j.carbon.2016.04.008)<br>
<a id="ref-10"></a>[10] X. Jin, et al., Comparison of Li-ion battery degradation models for system design and control algorithm development, *Proc. Am. Control Conf.* (2017) 74–79. [doi:10.23919/ACC.2017.7962933](https://doi.org/10.23919/ACC.2017.7962933)<br>
<a id="ref-11"></a>[11] E. Redondo-Iglesias, P. Venet, S. Pelissier, Calendar and cycling ageing combination of batteries in electric vehicles, *Microelectron. Reliab.* 88–90 (2018) 1212–1215. [doi:10.1016/j.microrel.2018.06.113](https://doi.org/10.1016/j.microrel.2018.06.113)<br>
<a id="ref-12"></a>[12] W. Ai, B. Wu, E. Martínez-Pañeda, A coupled phase field formulation for modelling fatigue cracking in lithium-ion battery electrode particles, *J. Power Sources* 544 (2022) 231805. [doi:10.1016/j.jpowsour.2022.231805](https://doi.org/10.1016/j.jpowsour.2022.231805)<br>
<a id="ref-13"></a>[13] J.A. Gilbert, I.A. Shkrob, D.P. Abraham, Transition metal dissolution, ion migration, electrocatalytic reduction and capacity loss in lithium-ion full cells, *J. Electrochem. Soc.* 164 (2) (2017) A389. [doi:10.1149/2.1111702jes](https://doi.org/10.1149/2.1111702jes)<br>
<a id="ref-14"></a>[14] X. Lin, K. Khosravinia, X. Hu, J. Li, W. Lu, Lithium plating mechanism, detection, and mitigation in lithium-ion batteries, *Prog. Energy Combust. Sci.* 87 (2021) 100953. [doi:10.1016/j.pecs.2021.100953](https://doi.org/10.1016/j.pecs.2021.100953)<br>
<a id="ref-15"></a>[15] C.R. Birkl, M.R. Roberts, E. McTurk, P.G. Bruce, D.A. Howey, Degradation diagnostics for lithium ion cells, *J. Power Sources* 341 (2017) 373–386. [doi:10.1016/j.jpowsour.2016.12.011](https://doi.org/10.1016/j.jpowsour.2016.12.011)<br>
<a id="ref-16"></a>[16] L. Kong, M. Pecht, Lithium-ion Battery Technology - What is the Energy Density of a Lithium-Ion Battery?, Center for Advanced Life Cycle Engineering (CALCE) Battery Research Group, University of Maryland, 2020. [Online](https://www.batterypoweronline.com/news/a-look-inside-your-battery-watching-the-dendrites-grow/)<br>
<a id="ref-17"></a>[17] K.R. Mallon, F. Assadian, B. Fu, Analysis of on-board photovoltaics for a battery electric bus and their impact on battery lifespan, *Energies* 10 (2017). [doi:10.3390/en10070943](https://doi.org/10.3390/en10070943)<br>
<a id="ref-18"></a>[18] C. Zhou, K. Qian, M. Allan, W. Zhou, Modeling of the cost of EV battery wear due to V2G application in power systems, *IEEE Trans. Energy Convers.* (2011). [Online](https://ieeexplore.ieee.org/document/5958591)<br>
<a id="ref-19"></a>[19] M. Dubarry, A. Devie, K. McKenzie, Durability and reliability of electric vehicle batteries under electric utility grid operations: Bidirectional charging impact analysis, *J. Power Sources* (2017). [doi:10.1016/j.jpowsour.2017.05.015](https://doi.org/10.1016/j.jpowsour.2017.05.015)<br>
<a id="ref-20"></a>[20] K. Uddin, T. Jackson, W.D. Widanage, G. Chouchelamane, P.A. Jennings, J. Marco, On the possibility of extending the lifetime of lithium-ion batteries through optimal V2G facilitated by an integrated vehicle and smart-grid system, *Energy* 133 (2017) 710–722. [doi:10.1016/j.energy.2017.04.116](https://doi.org/10.1016/j.energy.2017.04.116)<br>
<a id="ref-21"></a>[21] K. Uddin, M. Dubarry, M.B. Glick, The viability of vehicle-to-grid operations from a battery technology and policy perspective, *Energy Policy* (2018). [doi:10.1016/j.enpol.2017.11.015](https://doi.org/10.1016/j.enpol.2017.11.015)<br>
<a id="ref-22"></a>[22] K. Schwenk, S. Meisenbacher, B. Briegel, T. Harr, V. Hagenmeyer, R. Mikut, Integrating battery aging in the optimization for bidirectional charging of electric vehicles, *IEEE J. Electrochem. Soc.* (2023) A616–A628. [Online](https://ieeexplore.ieee.org/document/9493733)<br>
<a id="ref-23"></a>[23] P. Rong, M. Pedram, An analytical model for predicting the remaining battery capacity of lithium-ion batteries, *IEEE Trans. Very Large Scale Integr. (VLSI) Syst.* 14 (5) (2006) 441–451. [doi:10.1109/TVLSI.2006.876094](https://doi.org/10.1109/TVLSI.2006.876094)<br>
<a id="ref-24"></a>[24] J. Wang, et al., Degradation of lithium ion batteries employing graphite negatives and nickel–cobalt–manganese oxide + spinel manganese oxide positives: part 1, aging mechanisms and life estimation, *J. Power Sources* 269 (2014) 937–948. [doi:10.1016/j.jpowsour.2014.07.030](https://doi.org/10.1016/j.jpowsour.2014.07.030)<br>
<a id="ref-25"></a>[25] CBS, Hoeveel rijden personenauto's?, 2021. [Online](https://www.cbs.nl/nl-nl/visualisaties/verkeer-en-vervoer/verkeer/verkeersprestaties-personenautos)<br>
<a id="ref-26"></a>[26] German Federal Ministry for Digital and Transport, Mobility in Germany study, 2017. [Online](https://www.bmvi.de/EN/Services/Statistics/Mobility-in-Germany/mobility-in-germany.html)<br>
<a id="ref-27"></a>[27] ElaadNL, Open datasets for electric mobility research, 2020. [Online](https://platform.elaad.io/analyses/ElaadNL_opendata.php)<br>
<a id="ref-28"></a>[28] R. Perez, R. Seals, J. Michalsky, All-weather model for sky luminance distribution — preliminary configuration and validation, *Sol. Energy* (1993).<br>
<a id="ref-29"></a>[29] Y.-L. Lee, T. Tjhung, Rainflow cycle counting techniques, *Metal Fatigue Analysis Handbook* (2012) 89–114. [doi:10.1016/B978-0-12-385204-5.00003-3](https://doi.org/10.1016/B978-0-12-385204-5.00003-3)<br>
<a id="ref-30"></a>[30] M. Schimpe, M.E. von Kuepach, M. Naumann, H.C. Hesse, K. Smith, A. Jossen, Comprehensive modeling of temperature-dependent degradation mechanisms in lithium iron phosphate batteries, *J. Electrochem. Soc.* 165 (2018) A181–A193. [doi:10.1149/2.1181714jes](https://doi.org/10.1149/2.1181714jes)<br>
<a id="ref-31"></a>[31] M. Safari, C. Delacourt, Aging of a commercial graphite/LiFePO<sub>4</sub> cell, *J. Electrochem. Soc.* 158 (2011) A1123–A1135. [doi:10.1149/1.3614529](https://doi.org/10.1149/1.3614529)<br>
<a id="ref-32"></a>[32] S. Käbitz, et al., Cycle and calendar life study of a graphite\|LiNi<sub>1/3</sub>Mn<sub>1/3</sub>Co<sub>1/3</sub>O<sub>2</sub> Li-ion high energy system. Part A: Full cell characterization, *J. Power Sources* 239 (2013) 572–583. [doi:10.1016/j.jpowsour.2013.03.045](https://doi.org/10.1016/j.jpowsour.2013.03.045)<br>
<a id="ref-33"></a>[33] B. Li, et al., A review of solid electrolyte interphase (SEI) and dendrite formation in lithium batteries, *Electrochem. Energy Rev.* 6 (1) (2023) 7. [doi:10.1007/s41918-022-00147-5](https://doi.org/10.1007/s41918-022-00147-5)<br>
<a id="ref-34"></a>[34] Y. Li, et al., Data-driven health estimation and lifetime prediction of lithium-ion batteries: A review, *Renew. Sustain. Energy Rev.* 113 (2019). [doi:10.1016/j.rser.2019.109254](https://doi.org/10.1016/j.rser.2019.109254)<br>
<a id="ref-35"></a>[35] A. Soto, A. Berrueta, M. Mateos, P. Sanchis, A. Ursua, Impact of micro-cycles on the lifetime of lithium-ion batteries: An experimental study, *J. Energy Storage* 55 (2022). [doi:10.1016/j.est.2022.105343](https://doi.org/10.1016/j.est.2022.105343)<br>
<a id="ref-36"></a>[36] A. Marongiu, M. Roscher, D.U. Sauer, Influence of the vehicle-to-grid strategy on the aging behavior of lithium battery electric vehicles, *Appl. Energy* 137 (2015) 899–912. [doi:10.1016/j.apenergy.2014.06.063](https://doi.org/10.1016/j.apenergy.2014.06.063)<br>
<a id="ref-37"></a>[37] M. Petit, E. Prada, V. Sauvant-Moynot, Development of an empirical aging model for Li-ion batteries and application to assess the impact of vehicle-to-grid strategies on battery lifetime, *Appl. Energy* 172 (2016) 398–407. [doi:10.1016/j.apenergy.2016.03.119](https://doi.org/10.1016/j.apenergy.2016.03.119)<br>
<a id="ref-38"></a>[38] A. Leippi, M. Fleschutz, M.D. Murphy, A review of EV battery utilization in demand response considering battery degradation in non-residential vehicle-to-grid scenarios, *Energies* 15 (9) (2022) 3227. [doi:10.3390/en15093227](https://doi.org/10.3390/en15093227)<br>

## Background

This paper builds on my MSc thesis in Sustainable Energy Technology at TU Delft, carried out as a graduate research intern at Lightyear (2022). Parts of the work were presented at the PVinMotion 2023 conference.

## Citation

```bibtex
@article{Kouzelis2025,
  title   = {Analysis of vehicle-integrated photovoltaics and vehicle-to-grid on electric vehicle battery life},
  author  = {Kouzelis, Antonios and Linders, Koen and Bandyopadhyay, Soumya and Chandra Mouli, Gautham Ram},
  journal = {Journal of Power Sources},
  volume  = {631},
  pages   = {236117},
  year    = {2025},
  doi     = {10.1016/j.jpowsour.2024.236117}
}
```

## License

The paper, figures and text in this repository are reproduced from the open-access article © 2025 The Authors, published by Elsevier B.V. under the [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/).
