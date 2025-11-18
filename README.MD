Domain Analysis: Earthquake Damage Prediction



This domain analysis explores the context, components, and data features influencing the prediction of building damage following an earthquake. The goal of the project is to model earthquake-induced structural damage levels (damage\_grade 1–3) using building characteristics and location-based data.



1. Domain Overview Earthquake Damage Prediction involves assessing the potential severity of damage sustained by buildings during seismic events. The model uses pre-earthquake attributes such as structure type, materials, location, and construction quality to predict post-event damage grades. This analysis supports disaster response planning, urban resilience strategies, and building code enforcement.
2. Key Data Components Component Description Example Features Building Identification Unique identifiers for each structure. building\_id, geo\_level\_1\_id, geo\_level\_2\_id Geographic Data Location indicators influencing seismic intensity and soil type. geo\_level\_3\_id, land\_surface\_condition Structural Attributes Physical design and material makeup of the building. count\_floors\_pre\_eq, foundation\_type, roof\_type Material \& Quality Type and strength of materials used in construction. superstructure\_mud\_mortar\_stone, superstructure\_rc\_non\_engineered Usage Information Purpose and occupancy patterns affecting vulnerability. building\_use, plan\_configuration Target Variable The level of damage sustained by the building. damage\_grade (1=low, 2=medium, 3=high)
3. Domain Understanding Building vulnerability to earthquakes depends on a combination of physical, material, and environmental factors. Structural features such as height, age, and foundation type significantly affect seismic resilience. Non-engineered masonry buildings and structures with poor foundations tend to suffer higher damage grades. Environmental factors like soil condition and topography also influence shaking intensity. Buildings constructed on loose or soft soil experience amplified ground motion, resulting in greater damage.
4. Data Characteristics The dataset is tabular, containing both categorical and numerical variables. Typical datasets include 25,000–30,000 building records with 35–40 input variables. The target variable, damage\_grade, is ordinal (1–3) and moderately imbalanced. Categorical features such as material type and foundation are label-encoded for use in tree-based models.
5. Domain-Driven Insights • Mud and stone superstructures show higher destruction probabilities (grade 3). • Reinforced concrete (RC) structures are associated with lower damage grades (1–2). • Older buildings and those with more floors face increased risk of partial or total collapse. • Regions with soft soil and poor foundations record higher average damage severity.
6. Modeling Implications The earthquake damage prediction task is an ordinal classification problem. Models must respect the ordered nature of the target variable, making metrics such as Quadratic Weighted Kappa (QWK) more suitable than simple accuracy. Tree-based algorithms like Random Forest and LightGBM perform well with mixed feature types and non-linear relationships.
7. Practical Applications • Government agencies: Identify high-risk structures for inspection and retrofitting. • Insurance companies: Estimate risk exposure and guide policy premiums. • Urban planners: Incorporate vulnerability indices into zoning and building codes. • Disaster response teams: Prioritize relief and rescue operations post-earthquake.
8. Conclusion Domain analysis of earthquake damage prediction highlights the critical role of structural integrity, material quality, and geographic conditions in determining building resilience. Understanding these factors provides a foundation for creating robust, interpretable models that inform risk mitigation and disaster management decisions.





Comparing the accuracy and F1-scores of LightGBM and Random Forest Based on the classification reports from the LightGBM and Random Forest models:



Accuracy:



* LightGBM: **0.7214** Random Forest: **0.6517** 



* F1-scores:

LightGBM: Damage Grade 1: 0.5320 Damage Grade 2: 0.7788 Damage Grade 3: 0.6508 Random Forest: Damage Grade 1: 0.5616 Damage Grade 2: 0.6686 Damage Grade 3: 0.6587



* LightGBM \*\* \*\*shows a higher overall accuracy and significantly better F1-score for Damage Grade 2. Random Forest has slightly better F1-scores for Damage Grade 1 and 3.





