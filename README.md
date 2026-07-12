# Great Fergana Canal Decadal Water Consumption Dataset

## Overview

This dataset contains historical decadal water consumption records from the Great Fergana Canal, one of the major open irrigation canal systems in Central Asia. The dataset is intended for research on hydrological forecasting, irrigation water management, multivariate time-series modeling, and artificial intelligence-based decision support for open canal systems.

The dataset provides a long-term, multi-point representation of water consumption and water distribution patterns across hydraulically connected canal sections. It is particularly suitable for spatiotemporal forecasting tasks, where both seasonal variation and inter-section relationships are important.

## Study Area

The Great Fergana Canal is an important irrigation infrastructure in Uzbekistan and the wider Central Asian region. It plays a significant role in agricultural water supply and irrigation planning. The canal system is characterized by strong seasonal water demand, especially during the vegetation period, and lower water consumption during the non-vegetation period.

## Dataset Structure

The raw dataset contains 364 records and 37 columns.

- The first column identifies the irrigation year and the canal section.
- The remaining 36 columns represent decadal observations within one irrigation year.
- Each month is divided into three ten-day periods.
- The annual cycle is organized from April to March.

Each observed irrigation year includes seven canal-related monitoring points:

1. 1–2 section boundary
2. Water withdrawal from section 2 for irrigation
3. 2–3 section boundary
4. Water withdrawal from section 3 for irrigation
5. 3–4 section boundary
6. Water withdrawal from section 4 for irrigation
7. Tajikistan border point

## Temporal Resolution

The dataset uses decadal temporal resolution. In this context, one decade refers to a ten-day period within a month. Each month is divided into three decades: I, II, and III. Therefore, one irrigation year contains 36 decadal observations.

## Observation Period

The dataset covers 52 observed irrigation years within the period from 1960–1961 to 2014–2015.

## Model-Ready Representation

For spatiotemporal forecasting experiments, the raw tabular data can be reorganized into a three-dimensional tensor:

```text
52 × 36 × 7