# Agricultural Field Analysis Report

**Prepared for:** Producer  
**Analysis Period:** 2020 - 2023  
**Total Fields Analyzed:** 25 fields | **Total Acres:** ~104,000

---

## Executive Summary

This report summarizes four years of crop production, soil conditions, and weather patterns across 25 agricultural fields. The analysis combines satellite-derived crop data, soil survey information, and daily weather records to provide a comprehensive view of your operation.

### Key Findings at a Glance

| Finding                               | What It Means                                                              |
| ------------------------------------- | -------------------------------------------------------------------------- |
| **Corn dominates** (38% of plantings) | Your primary grain crop, reliable performer                                |
| **Strong rotation practice**          | Corn-Soybean rotation is excellent for soil health and nitrogen management |
| **Good soil health**                  | Average organic matter 3.2% - above typical for the region                 |
| **Adequate heat for crops**           | Growing season temperatures support strong yield potential                 |

---

## 1. Your Fields at a Glance

### Field Size Distribution

![Field Size Distribution](plots/field_size_distribution.png)

Your 25 fields range from small parcels (125 acres) to large commercial operations (9,652 acres). The average field size is 4,161 acres, with most fields falling in the 2,000-5,000 acre range.

**What this means:** You have a good mix of field sizes, which can help with crop diversity and risk management.

---

## 2. Crop Production Summary

### What Was Grown Each Year

![Crop Distribution by Year](plots/crop_distribution_by_year.png)

**Key Observations:**

- **Corn** was the most consistent crop, planted on 9-10 fields each year
- **Winter Wheat** maintained stable presence with 5-7 fields annually
- **Soybeans** were typically planted in rotation with corn - alternating years
- **Alfalfa** showed consistent coverage as a perennial hay crop

### Crop Rotation Patterns

![Crop Rotation Heatmap](plots/crop_rotation_heatmap.png)

This chart shows how crops transitioned from one year to the next. The most common pattern was **corn following soybeans** and vice versa - a practice that helps:

- Break pest and disease cycles
- Improve soil nitrogen levels
- Reduce fertilizer costs
- Maintain yield consistency

**What this means:** Your rotation strategy is well-aligned with best practices for the region.

---

## 3. Soil Health Overview

### Soil Property Distributions

![Soil Property Distributions](plots/soil_property_distributions.png)

Your fields show strong soil health indicators:

| Property                   | Your Average | What's Typical | Assessment                             |
| -------------------------- | ------------ | -------------- | -------------------------------------- |
| **Organic Matter**         | 3.2%         | 2.0-3.0%       | **Good** - above average               |
| **pH Level**               | 6.4          | 6.0-7.0        | **Good** - ideal for most crops        |
| **Clay Content**           | 32%          | 20-40%         | **Good** - medium-textured soils       |
| **CEC (Nutrient Holding)** | 23.4         | 15-25          | **Good** - adequate nutrient retention |

### Drainage Characteristics

![Drainage Distribution](plots/drainage_distribution.png)

Most of your fields (68%) have well-drained soils, which is ideal for row crops like corn and soybeans. About 20% have poorly drained areas that may need attention during wet springs.

### Soil and Crop Relationships

![Soil by Crop Scatter](plots/soil_by_crop_scatter.png)

This analysis shows how soil conditions vary across different crops. Fields planted to corn tend to have higher organic matter, while wheat fields show wider pH ranges.

---

## 4. Growing Season Weather

### Temperature and Precipitation Trends

![Weather Temperature and Precipitation](plots/weather_temp_precip.png)

**Temperature Patterns:**

- Average growing season temperatures were consistent across all four years
- Normal variation supports typical crop development timelines

**Precipitation:**

- Total annual precipitation ranged from 18,543mm to 21,071mm
- Adequate moisture for crop production throughout the analysis period

### Growing Degree Days (GDD)

![GDD by Crop](plots/gdd_by_crop.png)

Growing Degree Days measure the heat available for crop growth. Higher GDD generally means more potential for crop development:

| Crop             | Average GDD | What This Means                   |
| ---------------- | ----------- | --------------------------------- |
| **Alfalfa**      | 1,894       | Strong growth potential           |
| **Corn**         | 1,849       | Excellent for maturity            |
| **Soybeans**     | 1,730       | Adequate for development          |
| **Winter Wheat** | 1,717       | Harvested before peak summer heat |

**What this means:** Your growing season provides adequate heat accumulation for these crops to reach maturity.

---

## 5. Data Quality Validation

### Satellite Data Comparison

![CDL Raster Validation](plots/cdl_raster_csv_comparison.png)

We validated the satellite-derived crop data against official records. The comparison confirms the accuracy of the crop classification data used in this analysis.

---

## 6. Key Relationships in Your Data

### How Soil Properties Connect

![Correlation Heatmap](plots/correlation_heatmap.png)

This chart shows how different soil properties relate to each other:

- **Clay and Sand** are strongly opposite (as one increases, the other decreases) - this is normal soil behavior
- **CEC (nutrient holding capacity) and Clay** are positively related - more clay means better nutrient retention
- **Field size and soil properties** show no significant relationship - soil quality is independent of field size

---

## 7. Recommendations

Based on this analysis, here are actionable insights for your operation:

### 1. Continue Current Rotation Practices

Your corn-soybean rotation is working well. This pattern helps maintain soil health and reduces input costs.

### 2. Monitor Low-Organic Matter Fields

A few fields show organic matter below 2.5%. Consider cover crops or reduced tillage to build soil health over time.

### 3. Address Poorly Drained Areas

Five fields have poorly drained soils. These areas may benefit from:

- Tile drainage installation
- Selection of more tolerant crop varieties
- Avoiding early spring planting when soils are wet

### 4. Maintain pH Monitoring

Some fields trend toward lower pH (5.8-6.0). Regular soil testing will help determine if lime applications are needed.

### 5. Leverage Weather Data

The 2020-2023 weather data shows adequate heat and moisture. Continue using this information for planting and harvest timing decisions.

---

## 8. Data Sources

This analysis used data from:

- **USDA NASS Cropland Data Layer (CDL)** - Satellite-derived crop classifications
- **USDA NRCS SSURGO** - Soil survey data
- **NASA POWER** - Daily weather records (temperature, precipitation, solar radiation)

---

_Report generated: March 2026_

_This analysis is based on publicly available agricultural data and is intended for informational purposes. Field-level verification is always recommended for management decisions._
