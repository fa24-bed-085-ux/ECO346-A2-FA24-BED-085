# Data Visualization Assignment 2

**Course:** ECO346  
**Registration Number:** FA24-BED-085  
**Section:** A  
**Focus Country:** Cyprus

## Q1: Country Rankings

The six selected countries are Cyprus, Israel, Barbados, Saint Lucia, Namibia, and Pakistan. Pakistan is included as a benchmark for comparison.

Three indices were calculated using different methods:

- **I1:** Arithmetic mean of the first five indicators.
- **I2:** Geometric mean of the first five indicators.
- **I3:** Arithmetic mean of all six indicators.

The rankings of the six selected countries are shown below.

| Country | I1 Rank | I2 Rank | I3 Rank |
|---|---:|---:|---:|
| Cyprus | 8 | 8 | 8 |
| Israel | 45 | 46 | 41 |
| Barbados | 78 | 77 | 72 |
| Saint Lucia | 100 | 108 | 90 |
| Namibia | 110 | 104 | 106 |
| Pakistan | 116 | 117 | 128 |

Cyprus ranks 8th in all three indices, showing a strong and consistent performance. Israel also performs well, ranking between 41st and 46th. Barbados has a middle-level position, while Saint Lucia and Namibia have lower rankings. Pakistan ranks lowest among the six selected countries.

The rankings show that changing the indicators from I1 to I3 generally causes greater changes than changing the calculation method from I1 to I2. This shows that the choice of indicators can affect a country's position. Cyprus maintains the same rank in all three methods, showing consistency.

## Q2: Relationship Between Indicators

The correlation heatmap is used to examine the relationships between the development indicators. Female labour force participation is the least correlated indicator with the other indicators.

This means that female labour force participation does not always move in the same direction as the other development measures. Including it in the index adds another aspect of development.

The parallel coordinates graph compares the six selected countries across the indicators. It helps us see how each country's development profile is different. Pakistan has relatively low values for some indicators, including tertiary education and female labour force participation. The graph shows that countries can perform differently across indicators.

## Q3: GDP per Capita in Cyprus (1950–2022)

The four-panel graph shows the changes in GDP per capita in Cyprus from 1950 to 2022. The linear scale shows the actual increase in GDP, while the log scale makes long-term growth easier to compare.

The base year selected for the index is 1950, with an index value of 100. The index shows the growth in GDP per capita compared with the base year.

The centered five-year moving average smooths short-term fluctuations, while the HP filter shows the long-term trend. These methods help explain the overall direction of economic growth.

The average annual growth rate of GDP per capita in Cyprus from 1950 to 2022 is **3.32%**.

## Q4: Long-Run GDP per Capita Comparison

The analysis covers 141 countries from 1950 to 2022. The trajectory graph compares GDP per capita across countries and highlights the six selected countries.

The doubling-year analysis shows when each country's GDP per capita first became twice its 1950 level.

| Country | Doubling Year |
|---|---:|
| Cyprus | 1968 |
| Israel | 1964 |
| Barbados | 1966 |
| Saint Lucia | 1976 |
| Namibia | 2011 |
| Pakistan | 1983 |

The sigma convergence graph shows that the standard deviation of log GDP per capita for the six selected countries increased from **0.63 in 1950** to **0.76 in 2022**. This indicates that income differences among these six countries increased over time, showing divergence rather than convergence.

The event-time graph compares countries relative to their own doubling year. It helps us understand how GDP per capita changed before and after each country reached twice its 1950 level.

## Conclusion

This assignment compares development indicators and long-run GDP per capita for six selected countries. The results show that Cyprus has a consistently high ranking among the selected countries and experienced an average annual GDP-per-capita growth rate of **3.32%** between 1950 and 2022. The sigma convergence results indicate that differences in GDP per capita among the six selected countries increased between 1950 and 2022.
