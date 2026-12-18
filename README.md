Real-Estate-Market-Trends-PowerBI
 Power BI real estate analysis of property values, rental yield, supply, vacancy and investment potential across 15 neighbourhoods, with a star-style data model, Power Query and DAX.  Topics: powerbi, dax, power-query, data-analysis, data-visualization, data-modeling, real-estate, business-intelligence


A Power BI report analyzing property values, rental income, property supply, and investment potential across 15 neighbourhoods.

The dataset includes 175 properties and 700 property valuations covering June 2022 to June 2025.

TABLE OF CONTENTS

Overview

Key Findings

Project Structure

Data Source

Data Model

Star Schema

Tables

Relationships

Report Pages

DAX Measure Library

Power Query Transformations

Getting Started

Conclusions and Recommendations

Limitations of the Analysis

OVERVIEW

This project addresses 11 business questions about the real estate market.

Key questions include:

How do property values change over time?

Which neighbourhoods offer the highest rental yield?

Where is property supply concentrated?

Which areas show high demand or potential oversupply?

Which neighbourhoods offer promising investment opportunities?

KEY FINDINGS

Topic

Finding

Property Value Growth

Average value increased by 11.7%, from 240,574 in 2022 to 268,741 in 2025.

Gross Rental Yield

Portfolio average is 4.12%. Oak Rowan leads at 4.56%, followed by Court Rise at 4.49%.

Property Size

The smallest 25% of properties generate 4.28% gross yield and 2.29% net yield. The largest 25% generate 4.14% gross yield and 3.40% net yield.

Property Supply

Apartments account for 54% of the total inventory. Square Vale has the highest number of properties, with 17 units.

Vacancy Rate

Portfolio vacancy is 8%. Elm Maple has the highest vacancy rate at 25%, representing 3 of 12 properties.

Investment Opportunities

Oak Rowan and Court Rise combine higher rental yields, zero vacant units, and below-average property values.

Net yield is calculated as:

(Annual Rent - Total Costs) / Latest Market Value.

This calculation assumes annual property costs. The report measures gross yield as its primary rental return indicator.

Each neighbourhood contains between 8 and 17 properties. Treat neighbourhood rankings as indicators for further investigation, not definitive market conclusions.

PROJECT STRUCTURE

Real-Estate-Market-Trends-PowerBI/
│
├── data/
│   ├── Neighbourhoods.csv
│   ├── Property Characteristics.csv
│   ├── Property_Costs.csv
│   ├── Property_Valuations.csv
│   └── Rental_Records.csv
│
├── docs/
│   └── business_questions.md
│
├── images/
│   ├── market_overview.png
│   ├── price_rental_analysis.png
│   ├── property_supply_analysis.png
│   └── investment_analysis.png
│
├── Real Estate Market Trends.pbix
│
└── README.md

DATA SOURCE

The project uses five CSV files stored in the data folder.

The files contain information about:

Neighbourhood characteristics.

Property details and physical attributes.

Property valuations.

Rental records and occupancy.

Property operating costs.

Note: The original data does not specify a currency for monetary values.

DATA MODEL

STAR SCHEMA

The data model connects neighbourhoods, properties, valuations, rental records, and property costs.

erDiagram
    Neighbourhoods ||--o{ Property_Characteristics : contains
    Property_Characteristics ||--o{ Property_Valuations : valued_in
    Property_Characteristics ||--|| Rental_Records : rented_as
    Property_Characteristics ||--|| Property_Costs : costs
    Date_Table ||--o{ Property_Valuations : dates

The model follows a snowflake-style structure. The Neighbourhoods table connects to the valuation and rental data through Property Characteristics.

TABLES

Table

Rows

Content

Neighbourhoods

15

Name, value rate per sqm, transit access

Property Characteristics

175

Property type, rooms, areas, year built, energy rating, parking

Property_Valuations

700

Valuation date, method, market index, market value

Rental_Records

175

Occupancy, lease start, monthly rent

Property_Costs

175

Service charge, tax, insurance, maintenance, total costs

Date Table

1,461

Calendar dates from 2022 to 2025

RELATIONSHIPS

From

To

Cardinality

Property Characteristics[neighbourhood_id]

Neighbourhoods[id]

Many to One

Property_Valuations[property_id]

Property Characteristics[id]

Many to One

Property_Valuations[valued_on]

Date Table[Date]

Many to One

Rental_Records[property_id]

Property Characteristics[id]

One to One

Property_Costs[property_id]

Property Characteristics[id]

One to One

REPORT PAGES

Market Overview

Provides a general view of the property market, including property values, inventory, and market trends.



Price and Rental Analysis

Examines property value trends, rental income, and gross rental yield across neighbourhoods.



Property Supply Analysis

Examines property distribution, inventory concentration, occupancy, vacancy, and neighbourhood characteristics.



Investment Analysis

Compares property values, rental yields, transit access, and investment opportunities across neighbourhoods.



DAX MEASURE LIBRARY

The project includes the following DAX measures:

Group

Measures

Inventory

Total Properties, Property Inventory, Available Properties

Value

Average Property Value, Average Price per SQM, Previous Period Value, Property Value Growth %, Average Market Index

Rent and Return

Average Monthly Rent, Annual Rental Income, Gross Rental Yield %

Cost

Total Property Costs

Gross Rental Yield %

The measure uses the latest valuation date within the current filter context.

Gross Rental Yield % =
VAR d = MAX(Property_Valuations[valued_on])
VAR v =
    CALCULATE(
        SUM(Property_Valuations[market_value]),
        Property_Valuations[valued_on] = d
    )
RETURN
    DIVIDE([Annual Rental Income], v)

Property Value Growth %

This measure compares the average property value at each valuation date with the previous available valuation date.

Property Value Growth % =
VAR d = MAX(Property_Valuations[valued_on])
VAR p =
    CALCULATE(
        MAX(Property_Valuations[valued_on]),
        REMOVEFILTERS('Date Table'),
        Property_Valuations[valued_on] < d
    )
VAR prev =
    CALCULATE(
        AVERAGE(Property_Valuations[market_value]),
        REMOVEFILTERS('Date Table'),
        Property_Valuations[valued_on] = p
    )
RETURN
    IF(
        NOT ISBLANK(p),
        DIVIDE([Average Property Value] - prev, prev)
    )

POWER QUERY TRANSFORMATIONS

The data preparation process includes:

Promoting headers and assigning appropriate data types across all five source files.

Trimming text values and applying proper case to property_type.

Cleaning and trimming parking values.

Sorting properties by neighbourhood_id.

Removing duplicate properties based on id.

GETTING STARTED

Install Microsoft Power BI Desktop.

Clone or download this repository.

Open Real Estate Market Trends.pbix.

The imported dataset loads with the Power BI file.

To refresh the data, open Transform Data.

Update each Source path to point to your local data folder.

Select Close & Apply to load the updated data.

CONCLUSIONS AND RECOMMENDATIONS

CONCLUSIONS

Property values increased by 11.7% from June 2022 to June 2025, equivalent to approximately 3.8% annual growth. Yearly growth rates were 3.7%, 3.1%, and 4.4%.

Property costs account for 26% of gross rental income. Average gross rental yield is 4.12%, while average net rental yield is 3.03%.

Net rental yield shows greater variation across neighbourhoods than gross yield. Gross yield ranges from 3.73% to 4.56%, while net yield ranges from 2.30% to 3.64%.

Smaller properties face a greater cost burden. The smallest 25% generate 2.29% net yield, compared with 3.40% for the largest 25%.

Eight of the 15 neighbourhoods have no vacant properties. Areas with excellent transit access show 5.6% vacancy, compared with 11.1% in areas with limited transit access.

Elm Maple shows the weakest occupancy indicator, with a 25% vacancy rate compared with the portfolio average of 8%.

Oak Rowan and Court Rise combine above-average rental yields, zero vacancy, and below-average property values.

RECOMMENDATIONS

Prioritize Oak Rowan and Court Rise for further investment research. Review current listings and recent sales before making investment decisions.

Rank neighbourhoods by net rental yield. Add the following measure to the report:

Net Rental Yield % =
DIVIDE(
    [Annual Rental Income] - [Total Property Costs],
    [Average Property Value] * [Total Properties]
)

Give preference to properties above 1,100 sqm or with three or more bedrooms when operating costs are a key consideration.

Prioritize neighbourhoods with excellent or good transit access.

Investigate Elm Maple before making investment decisions. Identify the reasons behind its 25% vacancy rate.

Expand the dataset with rental history, property listing activity, and economic indicators such as inflation, interest rates, and household income.

LIMITATIONS OF THE ANALYSIS

Small Sample Size

Each neighbourhood contains between 8 and 17 properties. A single vacant unit changes the neighbourhood vacancy rate by approximately 6 to 12 percentage points.

Limited Rental History

Each property has one rental record. The dataset does not support an analysis of rental price changes over time.

Limited Demand Indicators

Vacancy rate is the only available demand indicator. The dataset does not include property listings, customer enquiries, or time on market.

Economic Indicator Limitations

The market index is the only available economic indicator. Property valuation calculations also use this index. Therefore, its relationship with property values does not establish an independent economic effect.

Estimated Property Values

Market values represent valuation estimates rather than confirmed property sale prices. Valuations occur once per year, providing four annual observations.

Rental Yield Assumptions

Gross rental yield includes listed rental income from vacant properties. Actual rental income may differ.

Cost Timing

Net rental yield assumes annual property costs. The original data does not specify the cost reporting period.

Data Units

Property areas range from 370 to 1,901 sqm, which is unusually large for residential properties. Monetary values also lack a currency label. Both details require confirmation from the data owner.

Data Source Paths

Power Query uses absolute file paths. Update the source paths before refreshing the dataset.
