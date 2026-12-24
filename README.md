# Bank Credit Sector Growth Monitor

## Project overview
Total credit growth hides which sectors drive it. This project uses Reserve Bank of India (RBI) data to show which sectors are large, which are growing fast, and which a bank's credit committee should review first.

- **Core data period:** 25 July 2025 to 31 May 2026, compared with a May 2025 base
- **Dataset:** 451 rows across 11 reporting dates
- **Context:** MBA Applied Finance, Chitkara Business School
- **Group members:** Aryan, Krish, Harshil, Ansh, Diya, Gurnoor, Adhisha

## Objectives
1. Compare credit outstanding and year-on-year growth across the main sectors.
2. Identify the fastest and slowest growing sub-sectors.
3. Check calculated growth rates against RBI-reported rates.
4. Recommend review priorities and state the limits of the data.

## Verified data sources
| Source | Used for |
| --- | --- |
| [RBI Sectoral Deployment of Bank Credit](https://rbi.org.in/Scripts/Data_Sectoral_Deployment.aspx) | Monthly sector-wise releases, including May 2026 (Press Release 2026-2027/575) |
| RBI Handbook of Statistics on the Indian Economy, Table 168 | Credit outstanding |
| RBI Bulletin, July 2026, Table 15 | May 2025 base and May 2026 growth |

## Project links and files
| Item | Location |
| --- | --- |
| Google Colab notebook | [Open notebook](https://colab.research.google.com/drive/1PMUYGP-DJiY6WYyHZVMqmavJNwJfSRIZ?usp=sharing) |
| NotebookLM | [Open NotebookLM](https://notebook.google.com/notebook/3d064f95-a52e-429e-9b3c-42261ec72b47) |
| Presentation | [presentation/](presentation/) |
| Capstone project report | [capstone/](capstone/) |
| Prompt engineering document | [prompt-engineering/](prompt-engineering/) |

## Tools used
- Google Colab with Python (pandas, Matplotlib, Seaborn) for data checks, analysis and charts
- NotebookLM for working with source documents
- AI assistants for research support and document drafting, with figures checked against sources
- Microsoft Word and PowerPoint for the report and presentation

## Key findings (31 May 2026)
- Non-food credit was ₹213.8 lakh crore, up 17.4% year on year.
- Personal loans were the largest of the four main sectors (₹70.2 lakh crore).
- Services grew fastest (20.4%), followed by industry (17.5%), personal loans (15.4%) and agriculture (14.9%).
- Services supplied 34.2% of the combined four-sector increase.
- Lending to NBFCs grew 33.7% and made up about 51% of the rise in services credit.
- Gold jewellery loans grew 105.5%. Part of this may reflect a reclassification since May 2024.
- Credit card outstanding grew 1.3%, and consumer durables loans fell 2.6%.

**Recommended review order:** NBFC exposure, then gold loans, then the personal-loan mix.

## Limitations
- Figures are provisional and may be revised.
- Sector data cover about 95% of non-food credit, so sector totals do not add up to the headline figure.
- Year-on-year growth in the dataset is available for May 2026 only.
- Credit growth alone says nothing about default risk or loan quality.

## My individual contribution
**Diya Singh**
- Prepared an individual research brief, *Indian Banking Credit Sector Growth Monitor*, which extends the analysis to funding pressure, asset quality, capital adequacy and monitoring KPIs.
- In the group project: conducted
- Conducted individual research on Indian banking credit growth analysed RBI data and sector wise credit growth trends evaluated Nbfc exp Gold loan and personal loan patterns identified key financial risk and Apis used ai assisted analysis to verify calculations and improve accuracy suggested recommendations for credit risk monitoring and asset quality
- 
