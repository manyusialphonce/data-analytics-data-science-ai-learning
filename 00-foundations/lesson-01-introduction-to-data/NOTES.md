# Lesson 01 — Introduction to Data

**Phase:** 00 — Data Foundations  
**Status:** In Progress  
**Lesson date:** 2026-12-30  
**Prerequisites:** None

## 1. Learning objectives
By the end of this lesson, you should be able to:
1. Define data and distinguish it from information and insight.
2. Explain qualitative and quantitative data.
3. Distinguish discrete and continuous quantitative variables.
4. Describe the main stages of a basic analytics lifecycle.
5. Explain why a business question must guide an analysis.

## 2. What is data?
**Data** are recorded observations, measurements, facts, or representations of entities and events. Data may be numeric, textual, categorical, dates, images, audio, or other digital forms.

Examples:
- A shop records that 20 bags of rice were sold.
- A transaction has a date, product identifier, quantity, and unit price.
- A customer selects a delivery location.
- A sensor records a temperature.

A value often has limited meaning without context. The number 20 is not useful until we know what it measures, its unit, where it came from, and when it was recorded.

### Important terms
- **Observation:** A recorded instance or measurement.
- **Variable:** A characteristic that can take different values, such as quantity or product category.
- **Record / row:** A collection of values describing one observation or entity instance.
- **Field / column:** A named variable in a tabular dataset.
- **Dataset:** An organized collection of related data.

## 3. Data, information, and insight
These terms are related but not interchangeable.

- **Data:** Raw recorded values. Example: daily sales amounts.
- **Information:** Data organized and interpreted in context. Example: total sales for each day of the month.
- **Insight:** A meaningful interpretation that helps explain a situation or informs a decision. Example: sales consistently fall on a particular weekday, suggesting a need to investigate staffing, stock availability, or customer demand.

An insight should be supported by evidence. A plausible explanation is not automatically proven by a pattern.

## 4. Main types of data

### 4.1 Qualitative (categorical) data
Qualitative data describe labels, groups, or qualities rather than measured amounts.

Examples:
- Product category: food, beverage, household
- Payment method: cash, card, mobile money
- Region: Dar es Salaam, Arusha, Mwanza

Two common forms:
- **Nominal:** Categories with no inherent order, such as payment method.
- **Ordinal:** Categories with a meaningful order, such as low, medium, and high satisfaction.

### 4.2 Quantitative (numeric) data
Quantitative data represent counts or measurements.

Two common forms:
- **Discrete:** Countable values, commonly whole-number counts. Examples: number of orders, number of customers, units sold.
- **Continuous:** Measurements that can take any value within a range, subject to measurement precision. Examples: weight, distance, duration, temperature.

Do not classify a variable only by whether its stored value looks numeric. A customer ID or postal code may contain digits but functions as a label, not a measured quantity.

## 5. Basic business example

| Product | Quantity sold | Unit price (TZS) |
|---|---:|---:|
| Rice | 20 | 2,500 |
| Sugar | 15 | 3,000 |
| Cooking oil | 10 | 8,000 |
| Flour | 25 | 2,000 |

Here:
- Product is categorical (nominal).
- Quantity sold is quantitative and discrete.
- Unit price is a quantitative monetary amount with a defined currency and precision.

A basic sales revenue calculation is:

**Revenue = Quantity sold × Unit price**

For rice: 20 × 2,500 = TZS 50,000.

**Important distinction:** Revenue is not profit. Profit requires cost information and, depending on the calculation, other expenses. Do not call sales revenue profit when costs are unavailable.

## 6. The analytics lifecycle
A practical analytics workflow commonly includes:

1. **Understand the business problem** — clarify the decision, stakeholder, scope, and success measure.
2. **Collect or access data** — identify relevant sources, permissions, time periods, and definitions.
3. **Assess data quality** — check missing values, duplicates, invalid values, inconsistent units, and coverage.
4. **Prepare and clean data** — correct or document issues using reproducible steps.
5. **Analyze** — calculate metrics, compare groups or periods, and test hypotheses.
6. **Visualize and communicate** — select a chart or table that makes the result understandable.
7. **Interpret and recommend** — explain what the evidence supports, its limitations, and possible actions.
8. **Monitor outcomes** — where appropriate, measure whether the decision produced the intended result.

The process is iterative. Analysis may reveal that more data or a better business question is needed.

## 7. Business question before tools
A weak request is: “Make a dashboard.”

A stronger analytical question is: “Which product categories generated the highest sales revenue during the last quarter, and how did their performance compare with the previous quarter?”

The stronger question defines:
- Business subject: product categories
- Metric: sales revenue
- Period: last quarter
- Comparison: previous quarter

A good analyst does not choose a tool first and then search for a problem. The business decision determines the data, method, and presentation.

## 8. Common mistakes
- Treating every numeric-looking field as a quantity.
- Confusing data with conclusions.
- Calling revenue profit without cost data.
- Assuming correlation proves causation.
- Ignoring currency, units, dates, or data definitions.
- Making recommendations unsupported by evidence.
- Starting analysis without clarifying the decision to be supported.

## 9. Key takeaways
- Data are recorded observations; context gives them meaning.
- Information organizes data; insight interprets evidence for understanding or action.
- Data can be qualitative or quantitative; quantitative variables can be discrete or continuous.
- The business problem should guide the analysis.
- Data quality and transparent limitations are essential.
- Revenue and profit are different financial measures.

## 10. Revision prompts
1. Explain the difference between data, information, and insight using a shop example.
2. Why is a customer ID not necessarily a quantitative measurement?
3. Give two discrete and two continuous variables.
4. Why should data quality be assessed before analysis?
5. What additional data would be needed to calculate profit?

## 11. Completion criteria
This lesson remains **In Progress** until the learner completes the exercises, submits the assessment, explains revenue versus profit correctly, and receives review and any required revision tasks.

## 12. Next lesson
**Lesson 02 — Data Types and Variables:** measurement scales, variable definitions, dates, identifiers, numeric precision, and how data types affect analysis.
