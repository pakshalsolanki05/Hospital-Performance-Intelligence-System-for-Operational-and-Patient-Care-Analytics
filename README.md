# Hospital Performance Intelligence System for Operational and Patient Care Analytics

Four linked Tableau dashboards that track how a group of hospitals is running, built on raw admissions data that I cleaned and validated in Python first. I made it during my Data Visualization internship at Infosys, where the project was called MedTrack_DV. The dashboards cover 10+ zones and hospitals.

## Why I built it

Raw admissions records can't tell a hospital manager whether beds are being used well or how long patients stay before going home. Someone has to clean the data, define the metrics once, and put them in a form a business team can filter without writing queries. This project does that.

## The dashboards

| Dashboard | What it covers |
|---|---|
| Patient Flow | How patients move through admission and care |
| Department Analytics | Performance compared across departments |
| Resource Utilization | How beds and other resources are being used |

Global filters apply to every dashboard. Parameter actions handle drill-downs, and navigation buttons connect the four views so they work as one tool.

## KPIs

The suite tracks six or more KPIs. The main ones are occupancy rate, readmission rate, average length of stay and bed utilization. Each KPI is defined once in the Python pipeline, so every dashboard reports the same number.

## Data quality

Before anything reached Tableau, the pipeline cleaned and validated the admissions data with Pandas and NumPy. The final dataset is more than 95% complete, with under 2% missing values.

## Repository

```
dashboard/   Tableau dashboard files
data/        Hospital admissions data
python/      Cleaning, validation and KPI engineering
reports/     Project reports
LICENSE
```

## Running it

```bash
git clone https://github.com/pakshalsolanki05/Hospital-Performance-Intelligence-System-for-Operational-and-Patient-Care-Analytics.git
cd Hospital-Performance-Intelligence-System-for-Operational-and-Patient-Care-Analytics
pip install pandas numpy
```

Run the scripts in `python/` to prepare the data, then open the workbook in `dashboard/` with Tableau Desktop or the free Tableau Public.

## Tools

Python (Pandas, NumPy) for the data pipeline and Tableau for the dashboards.

## About me

I'm Pakshal Solanki, a final-year B.E. student in Artificial Intelligence and Data Science at PES Modern College of Engineering, Pune. I worked on this with the Infosys analytics team remotely. You can reach me on [LinkedIn](https://www.linkedin.com/in/pakshal-solanki) or at 21pasolanki12096@gmail.com.

Released under the [MIT License](LICENSE).
