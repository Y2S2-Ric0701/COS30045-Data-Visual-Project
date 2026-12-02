# KNIME workflow road_crash_site_data: all 108 nodes

Tick each node off against the screenshot named next to its box. Chart nodes also list the figure title shown in their view.


## 0 · Prepare the national data  →  screenshots/01_0_prepare_data.png

- [ ] Excel Reader (#1) : National AIHW data (raw sheet)
- [ ] Row Filter (#2) : Traffic only (public roads)
- [ ] Missing Value (#3) : Blank counts = 0 (deaths blank = 0 deaths)
- [ ] Rule Engine (#4) : road_user (9 groups)
- [ ] Rule Engine (#5) : counterparty (6 plain-word groups)
- [ ] Rule Engine (#6) : sex (Male / Female / Other)
- [ ] Rule Engine (#7) : age_group (blank = Missing)
- [ ] Rule Engine (#8) : remoteness (blank = Missing)
- [ ] Column Filter (#9) : Keep the columns the site uses
- [ ] Column Renamer (#10) : Short column names

## Q1 · Who ends up in hospital?  →  screenshots/02_q1_who.png

- [ ] GroupBy (#11) : 1.1: add up by year, road_user
- [ ] Rule-based Row Filter (#12) : Drop empty groups
- [ ] Sorter (#13) : Sort
- [ ] CSV Writer (#14) : 1.1_road_users.csv
- [ ] GroupBy (#15) : 1.2: add up by year, road_user, sex
- [ ] Rule-based Row Filter (#16) : Drop empty groups
- [ ] Sorter (#17) : Sort
- [ ] CSV Writer (#18) : 1.2_men_and_women.csv
- [ ] GroupBy (#19) : 1.3: add up by year, road_user, age_group
- [ ] Rule-based Row Filter (#20) : Drop empty groups
- [ ] Sorter (#21) : Sort
- [ ] CSV Writer (#22) : 1.3_age.csv
- [ ] GroupBy (#61) : Fig 1.1: add up by road_user
- [ ] Sorter (#62) : Rank high → low
- [ ] Bar Chart (#63) : Fig 1.1 chart: road users  —  *Figure 1.1 · Which road users are hurt most? (2011–2021)*
- [ ] Pivot (#64) : Fig 1.2: one column per sex
- [ ] Math Formula (#65) : men %
- [ ] Math Formula (#66) : women %
- [ ] Sorter (#67) : Rank by men %
- [ ] Bar Chart (#68) : Fig 1.2 chart: men and women  —  *Figure 1.2 · Are men and women hurt differently? (2011–2021)*
- [ ] GroupBy (#69) : Fig 1.3: add up by age_group
- [ ] Row Filter (#70) : Drop missing age and 75+ (no upper age)
- [ ] Rule Engine (#71) : Age order
- [ ] Rule Engine (#72) : Years in each age group (75+ open)
- [ ] Math Formula (#73) : Patients per year of age
- [ ] Sorter (#74) : Youngest first
- [ ] Bar Chart (#75) : Fig 1.3 chart: age  —  *Figure 1.3 · Which age is most at risk? (2011–2021, per year of age)*

## Q2 · Is it getting better or worse?  →  screenshots/03_q2_trends.png

- [ ] GroupBy (#23) : 2.1 + 2.2 + 2.3: add up by year, road_user
- [ ] Rule-based Row Filter (#24) : Drop empty groups
- [ ] Sorter (#25) : Sort
- [ ] CSV Writer (#26) : 2.1+2.2+2.3_road_users_by_year.csv
- [ ] Pivot (#76) : Fig 2.1 + 2.2: one column per road user
- [ ] Number to String (#115) : year as text (for the area chart)
- [ ] Stacked Area Chart (#77) : Fig 2.1 chart: the total  —  *Figure 2.1 · Did the total go up? (2011–2021)*
- [ ] Line Plot (#78) : Fig 2.2 chart: each road user  —  *Figure 2.2 · Which groups are rising, and which are falling?*
- [ ] Row Filter (#79) : Fig 2.3: keep 2011 and 2021
- [ ] Pivot (#80) : One column per year
- [ ] Math Formula (#81) : Change % 2011 → 2021
- [ ] Sorter (#82) : Rank high → low
- [ ] Bar Chart (#83) : Fig 2.3 chart: change ranked  —  *Figure 2.3 · Who changed the most? (2011 → 2021)*

## Q3 · Where does it happen? (3.2 city or country)  →  screenshots/04_q3_2_city_or_country.png

- [ ] GroupBy (#27) : 3.2: add up by year, road_user, remoteness
- [ ] Rule-based Row Filter (#28) : Drop empty groups
- [ ] Rule Engine (#29) : deaths blank after 2019 (not recorded yet)
- [ ] Sorter (#30) : Sort
- [ ] CSV Writer (#31) : 3.2_city_or_country.csv
- [ ] Row Filter (#84) : Fig 3.2: 2011–2019 (deaths recorded)
- [ ] GroupBy (#85) : Add up by remoteness
- [ ] Row Filter (#86) : Drop missing area
- [ ] Math Formula (#87) : Deaths per 1,000 cases
- [ ] Bar Chart (#88) : Fig 3.2 chart: city or country  —  *Figure 3.2 · Is it more dangerous outside the cities? (2011–2019)*

## Q4 · What did they crash into?  →  screenshots/05_q4_what_they_hit.png

- [ ] GroupBy (#32) : 4.1 + 4.2 + 4.3: add up by year, road_user, counterparty
- [ ] Rule-based Row Filter (#33) : Drop empty groups
- [ ] Rule Engine (#34) : deaths blank after 2019 (not recorded yet)
- [ ] Sorter (#35) : Sort
- [ ] CSV Writer (#36) : 4.1+4.2+4.3_what_they_hit.csv
- [ ] GroupBy (#89) : Fig 4.1: add up by what they hit
- [ ] Math Formula (#90) : Share of cases %
- [ ] Sorter (#91) : Rank high → low
- [ ] Bar Chart (#92) : Fig 4.1 chart: what they hit  —  *Figure 4.1 · What do people crash into most? (2011–2021)*
- [ ] GroupBy (#93) : Fig 4.2: add up by road_user, what they hit
- [ ] Joiner (#95) : Add row total
- [ ] Math Formula (#96) : Share of row %
- [ ] Heatmap (#97) : Fig 4.2 chart: heatmap  —  *Figure 4.2 · Is it different for each road user? (rows add to 100%)*
- [ ] GroupBy (#94) : Row total per road user
- [ ] Row Filter (#98) : Fig 4.3: 2011–2019 (deaths recorded)
- [ ] GroupBy (#99) : Add up by what they hit
- [ ] Math Formula (#100) : Deaths per 1,000 cases
- [ ] Sorter (#101) : Rank high → low
- [ ] Bar Chart (#102) : Fig 4.3 chart: deadliest crashes  —  *Figure 4.3 · Which crashes are deadliest? (2011–2019)*

## Q5 · Who is hurt the worst?  →  screenshots/06_q5_severity.png

- [ ] GroupBy (#37) : 5.1 + 5.2 + 5.3: add up by year, road_user
- [ ] Rule-based Row Filter (#38) : Drop empty groups
- [ ] Rule Engine (#39) : deaths blank after 2019 (not recorded yet)
- [ ] Sorter (#40) : Sort
- [ ] CSV Writer (#41) : 5.1+5.2+5.3_outcomes.csv
- [ ] Row Filter (#60) : Fig 5: 2011–2019 (deaths recorded)
- [ ] GroupBy (#103) : Fig 5: add up by road_user
- [ ] Math Formula (#104) : Deaths per 1,000 cases
- [ ] Math Formula (#105) : Average days in hospital
- [ ] Math Formula (#106) : % of all cases
- [ ] Math Formula (#107) : % of all deaths
- [ ] Sorter (#108) : Rank by deaths per 1,000
- [ ] Bar Chart (#109) : Fig 5.1 chart: dying in hospital  —  *Figure 5.1 · Who is most likely to die in hospital? (2011–2019)*
- [ ] Sorter (#110) : Rank by average stay
- [ ] Bar Chart (#111) : Fig 5.2 chart: length of stay  —  *Figure 5.2 · Who stays in hospital longest? (2011–2019)*
- [ ] Bar Chart (#112) : Fig 5.3 chart: cases vs deaths  —  *Figure 5.3 · Is the biggest group also the worst hurt? (2011–2019)*

## Q3 · Where does it happen? (3.1 + 3.3 states, bottom box)  →  screenshots/07_q3_1_states.png

- [ ] Joiner (#47) : Add national Total
- [ ] Column Renamer (#48) : year, Total
- [ ] Column Resorter (#49) : Column order
- [ ] Sorter (#50) : Sort by year
- [ ] CSV Writer (#51) : 3.1+3.3_states.csv
- [ ] Excel Reader (#42) : State AIHW data (raw sheet, table 1: A–F)
- [ ] Rule-based Row Filter (#43) : Drop empty rows
- [ ] Rule Engine (#44) : State codes (Vic → VIC …)
- [ ] Pivot (#45) : One column per state (adds the two half-years)
- [ ] GroupBy (#46) : National total per year
- [ ] Rule Engine (#113) : Fig 3.1: one label for all years
- [ ] Bar Chart (#114) : Fig 3.1 chart: states  —  *Figure 3.1 · Which states have the most injuries? (2011–2021)*
- [ ] Line Plot (#59) : Fig 3.3 chart: each state over time  —  *Figure 3.3 · Is every state following the national trend? (2011–2021)*
