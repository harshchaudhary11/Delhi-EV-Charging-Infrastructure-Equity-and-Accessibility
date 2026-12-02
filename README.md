# Delhi-EV-Charging-Infrastructure-Equity-and-Accessibility
This project focuses on analyzing Delhi’s EV charging infrastructure to understand how well charging stations are distributed across the city. It uses Python and spatial data analysis to identify accessibility gaps, study regional inequalities, and find suitable locations for new charging stations to support better EV infrastructure planning.
## Requirements Library
1. Pandas:
Used for data manipulation, cleaning, preprocessing, handling missing values, merging datasets, and exploratory data analysis (EDA).
2. NumPy:
Used for numerical computations, multidimensional arrays, mathematical operations, statistical calculations, and efficient data processing.
3. SciPy:
Used for scientific computing, statistical hypothesis testing, probability distributions, mathematical optimization, and advanced statistical analysis.
4. Scikit-learn:
Used for implementing machine learning algorithms, including regression, classification, clustering, feature preprocessing, model training, and performance evaluation.
5. GeoPandas:
Used for geospatial data processing, geographical mapping, spatial joins, coordinate reference systems (CRS), and analyzing EV charging station locations.
6. Shapely:
Used for geometric operations such as creating points, lines, and polygons, calculating spatial relationships, identifying intersections, and generating geographical buffer zones.
7. Libpysal:
Used for spatial weights construction, geographical neighbourhood analysis, spatial connectivity, and preparing data for spatial statistical analysis.
8. ESDA:
Used for Exploratory Spatial Data Analysis (ESDA), including Global Moran's I, Local Moran's I (LISA), spatial autocorrelation, hotspot identification, and geographical clustering.
9. Matplotlib:
Used for creating data visualizations, statistical graphs, trend analysis, scatter plots, histograms, and graphical representations of research findings.

## Dataset

1.EV_dataset_with_Per_Kw_Prize_FINAL.csv
Features:

This dataset supports charging station distribution analysis, geographical mapping, vendor comparison, location-based analysis, and charging price exploration.

2.ward_metrics.csv

Features:

This dataset supports ward-level infrastructure analysis, geographical density comparisons, spatial autocorrelation research, and the identification of spatial patterns.

## Framework:

<img width="1600" height="1053" alt="WhatsApp Image 2026-12-02 at 19 31 06" src="https://github.com/user-attachments/assets/ee63ee26-4fab-4eee-8b45-ebdb50955dc4" />

## Output Figure:

1.
<img width="1600" height="727" alt="WhatsApp Image 2026-12-02 at 19 31 06 (1)" src="https://github.com/user-attachments/assets/1da563d2-9452-491a-b562-bd75a471f23a" />

We started with 1,974 raw charging-facility records. After applying the NCT boundary filter and retaining street/locality-level geocodes, the dataset was reduced to 1,347 records. We then applied a 30-metre spatial merging process to identify nearby records representing the same physical site. Finally, we obtained 849 audited facility sites.


2.
<img width="1551" height="1600" alt="WhatsApp Image 2026-12-02 at 19 31 06 (2)" src="https://github.com/user-attachments/assets/f2207786-2ab6-49cd-a579-a9fd86e47b1a" />
"This figure shows the spatial distribution of 849 audited EV charging facilities across Delhi. Red points represent plug-in charging stations, blue points represent battery-swapping stations, green points represent low-power AC charging points, and grey points represent unclassified facilities. The map helps identify geographical concentrations and areas where charging infrastructure is relatively sparse."


3.
<img width="1600" height="853" alt="WhatsApp Image 2026-12-02 at 19 31 07" src="https://github.com/user-attachments/assets/714d9645-6ab1-45c4-8013-af2dbd7cca86" />
"This figure examines spatial inequality. The left map represents charging-facility density per square kilometer at the ward level. The right map uses Local Moran's I, also called LISA, to identify spatial clusters. High–High areas indicate concentrations of high-density wards, while Low–Low areas indicate clusters of low-density wards. This analysis helps identify geographical inequality and potential infrastructure gaps."


4.
<img width="1600" height="765" alt="WhatsApp Image 2026-12-02 at 19 31 07 (1)" src="https://github.com/user-attachments/assets/1667f7cb-35df-454e-aa70-0523171034f4" />
"This figure analyses accessibility. The left panel calculates the nearest plug-in station distance using a 250-metre grid. The right panel shows cumulative geographical coverage for different facility types. It compares the area covered within 1.5 km and 3 km. This helps identify underserved areas and compare the geographical reach of different charging technologies."


5.
<img width="1600" height="800" alt="WhatsApp Image 2026-12-02 at 19 31 07 (3)" src="https://github.com/user-attachments/assets/ae95f3fd-7c8a-4d3f-9cbe-fea2088ab90c" />
"This figure represents historical EV adoption in Delhi from 2018 to 2025. Blue bars show annual EV registrations, while the orange line represents EV share as a percentage of total new vehicle registrations. The graph indicates a significant increase in EV adoption, particularly after 2021. These historical trends provide the baseline for forecasting future EV adoption and charging infrastructure requirements."


6.
<img width="1600" height="765" alt="WhatsApp Image 2026-12-02 at 19 31 07 (2)" src="https://github.com/user-attachments/assets/932ff3d2-4c66-4642-a52e-9b55155783e8" />
"This figure demonstrates optimal charging station placement. The left graph shows how geographical coverage increases as additional plug-in stations are introduced under 1.5 km and 3 km service-radius assumptions. The greedy algorithm selects candidate sites based on their additional coverage contribution. The right map displays the first 100 ranked proposed locations, alongside existing plug-in stations. This helps identify priority locations for future infrastructure development."


7.
<img width="1600" height="660" alt="WhatsApp Image 2026-12-02 at 19 31 07 (4)" src="https://github.com/user-attachments/assets/d4dcba37-1d92-463e-9ef8-c5db022f55a7" />
"This figure presents future EV adoption and stock projections under three scenarios: stalled, moderate and accelerated. The left graph forecasts EV share among new registrations, while the right graph estimates the total active EV stock using an eight-year vehicle-life assumption. The moderate scenario reaches approximately 2.35 million vehicles by 2035, while the accelerated scenario reaches approximately 2.9 million. These projections help estimate future charging infrastructure requirements."
