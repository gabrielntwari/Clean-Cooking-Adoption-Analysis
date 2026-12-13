# Clean cooking adoption in Rwanda

[Explore the analysis notebook](delegua_analytics.ipynb) · [Review the data table](delagua_stove_data.csv)

Start with the adoption outcome and household characteristics, then compare model errors across classes. The observed associations can inform follow-up research. They cannot establish the effect of an intervention.

**Map reproduction.** The notebook expects a nested directory for district boundaries. The repository includes a standalone `.shp` file. Obtain the corresponding `.shx`, `.dbf` and projection information from the same boundary release, keep the matching files together and update the notebook path before running the mapping cells.

**Machine Learning Analysis of Clean Cooking Adoption Patterns in Rwanda**

This project analyzes clean cooking stove adoption barriers in Rwanda using advanced machine learning techniques and geospatial analysis to identify intervention hotspots for targeted support programs.

## 📋 Overview

This analysis was conducted as part of a data analyst practical assessment for **DelAgua**, focusing on understanding the factors that influence clean cooking technology adoption in Rwandan communities. The study combines household survey data with geospatial information to predict adoption patterns and map high-priority intervention zones.

## 🎯 Objectives

- **Identify key barriers** to clean cooking stove adoption
- **Predict low-adoption areas** using machine learning models
- **Map geospatial hotspots** for targeted interventions
- **Provide actionable insights** for program implementation

## 🔬 Methodology

### Data Analysis Pipeline
1. **Exploratory Data Analysis** - Understanding adoption patterns and demographics
2. **Feature Engineering** - Creating predictive variables from survey responses
3. **Machine Learning Modeling** - Multiple algorithms for adoption prediction
4. **Geospatial Mapping** - Hotspot identification and visualization

### Models Implemented
- **Random Forest Classifier** - Ensemble learning for feature importance
- **Gradient Boosting** - Advanced tree-based prediction
- **Neural Networks (TensorFlow/Keras)** - Deep learning approach
- **Logistic Regression** - Baseline comparison model

### Key Features Analyzed
- Household demographics and income
- Geographic location (longitude/latitude)
- Access to markets and infrastructure
- Family size and composition
- Regional characteristics

## 📊 Key Findings

### High-Risk Intervention Zones Identified:

1. **Western Peak** (Longitude ~29.5, Latitude ~-1.6)
   - Highest concentration of low adoption
   - Geographically isolated areas
   - Priority zone for intervention

2. **Northern Corridor** (Longitude 29.6-29.85)
   - Market access challenges
   - Family size impact on adoption

3. **Eastern Edge** (Longitude 30.0+)
   - Diffuse low-adoption pattern
   - Broader geographic intervention needed

## 🛠 Technologies Used

- **Python** - Primary analysis language
- **scikit-learn** - Machine learning algorithms
- **TensorFlow/Keras** - Neural network implementation
- **Pandas & NumPy** - Data manipulation
- **Matplotlib & Seaborn** - Data visualization
- **Jupyter Notebook** - Interactive analysis environment

## 📈 Model Performance

The analysis achieved high predictive accuracy in identifying households likely to have low clean cooking adoption, enabling targeted intervention strategies that can maximize impact and resource allocation efficiency.

## 🗺 Geospatial Analysis

Advanced density mapping and hotspot analysis provide clear visualization of:
- **High-intensity intervention zones** (darkest red areas)
- **Geographic adoption patterns** across Rwanda
- **Targeted support recommendations** by region

## 📝 Business Impact

This analysis enables **DelAgua** and partners to:
- **Optimize resource allocation** by focusing on high-impact areas
- **Design targeted interventions** based on specific regional barriers
- **Improve program effectiveness** through data-driven targeting
- **Monitor and evaluate** intervention success rates

## 🔄 Future Work

- **Temporal analysis** - Tracking adoption changes over time
- **Intervention impact assessment** - Before/after program evaluation
- **Expanded feature engineering** - Additional demographic and economic variables
- **Real-time prediction system** - Operational deployment capabilities

## 👨‍💻 Author

**Gabriel Ntwari**  
Senior Data Scientist | Ministry of Finance and Economic Planning, Rwanda  
Carnegie Mellon University Africa Alumni

## 🏢 Acknowledgments

This analysis was conducted as part of a practical assessment for **DelAgua**, a leading clean energy company focused on improving health and environmental outcomes through clean cooking solutions in developing countries.

**DelAgua** - *Advancing clean cooking technologies and sustainable development across Africa*

---

## 📄 License

This project is for educational and assessment purposes. The analysis methodologies and insights are available for academic reference.

## 📞 Contact

For questions about this analysis:
- **Email**: ntwarig@alumni.cmu.edu
- **LinkedIn**: [gabriel-ntwari](https://linkedin.com/in/gabriel-ntwari)
- **Portfolio**: [gabriel-ntwari.netlify.app](https://gabriel-ntwari.netlify.app)

---

*This analysis demonstrates the application of advanced data science techniques to real-world sustainable development challenges in Rwanda.*
