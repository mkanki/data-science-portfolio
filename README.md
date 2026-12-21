## 🧠 Projects: Data Science – Machine learning
Welcome to my data science portfolio!

Disclaimer: These are independent research projects developed for educational and portfolio purposes. It is not affiliated with, commissioned by or endorsed by any university, research institution or external organisation.
<br> 

### Project #1: DECODING HEART DISEASE PREDICTION: EXPLORING MULTIFACTORIAL RISK FACTORS THROUGH MACHINE LEARNING

Business description: The World Health Organization (WHO) has approached our data science team to investigate the potential of machine learning to improve the early detection of heart disease using both traditional and non-traditional risk factors, including medical records, lifestyle and sleep health, genetic predispositions, and nutrition.

Goal: To evaluate a supervised machine learning model that predicts the likelihood of heart disease based on health and lifestyle indicators, and to assess its viability as an early detection support tool for healthcare professionals.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Heart Disease Prediction](https://github.com/mkanki/HEART_DISEASE_PREDICTION.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Classification | 	Decision Tree, Bagging | Synthetic Data|

Project Outcome: A series of classification models were evaluated to investigate their ability to predict heart disease risk. The results suggest that machine learning has the potential to identify patterns associated with early heart disease based on traditional and non-traditional risk factors. However, further improvements, such as incorporating larger and more diverse population-based datasets, addressing class imbalance, and exploring alternative machine learning algorithms, are required to improve predictive performance, reliability, and generalisability to support practical application.

<br> <br> 

### Project #2: EARLY DIABETES RISK PREDICTION IN HIGH-BURDEN COUNTRIES: A COMPARATIVE ANALYSIS OF CLASSIFICATION MODELS

Business description: The potential applications of machine learning for the early prediction of diabetes have expanded over the past decade. However, the International Diabetes Federation (IDF) recognises that many existing predictive models have predominantly been developed using data from Western and European populations. To address this population underrepresentation bias, our team of data scientists investigated early diabetes risk prediction across 10 countries with a high burden of diabetes, including India, Brazil, Mexico and Egypt.

Goal: To evaluate the performance of different machine learning classification algorithms and a meta-model in predicting diabetes risk across the 10 countries with the highest diabetes burden. Additionally, to investigate a range of traditional and non-traditional risk factors to develop a more inclusive and generalisable approach to predicting diabetes risk and supporting earlier intervention across diverse populations.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Diabetes risk prediction](https://github.com/mkanki/DIABETES_PREDICTION.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Classification | 	Decision Tree, Random Forest, SVM, KNN, Stacking | Synthetic Data|

Project Outcome: 
- best algorithm, did stacking improve performance, outcomes of feature importance
- Model performance: [Best-performing model] achieved the strongest results, with [metric, e.g. AUC of X, recall of X]. The meta-model [outperformed / performed comparably to / did not outperform] the individual algorithms, suggesting [brief interpretation].
Risk factors: Traditional factors such as [e.g. age, BMI, blood pressure] remained strong predictors. Non-traditional factors such as [e.g. diet, socioeconomic status, physical activity, environmental factors] [added predictive value / improved performance by X].
Generalisability: Performance [was consistent / varied] across countries, with [notable pattern, e.g. weaker results in countries with limited data].

<br> <br> 

### Project #3: THE 30-DAY CHALLENGE: UNCOVERING WHO IS AT RISK OF HOSPITAL READMISSION AND WHY

Business description: The Alfred Hospital (Melbourne, Victoria) has approached our data science team to investigate the use of machine learning to predict patient readmission within 30 days of hospital discharge, and to identify which key demographic factors and health indicators are contributing most to readmission.

Goal: To optimise a machine learning classification model to predict the risk of hospital readmission within 30 days of discharge and identify the demographic and clinical characteristics associated with a higher risk of readmission.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Hospital Readmission Risk](https://github.com/mkanki/HOSPITAL_READMISSION_RISK.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Classification | Logistic regression, Random forest, Boosting | Kaggle Dataset|

Project Outcome: Although multiple iterations of supervised classification models were tuned and tested, this investigation did not produce a model capable of reliably predicting 30-day hospital readmissions. Alternative machine learning algorithms, diverse datasets, and additional clinical, demographic and behavioural variables should be tested to improve predictive performance and model generalisability. Further research is also required before machine learning can reliably support clinical decision-making, particularly in relation to discharge planning and the prevention of avoidable hospital readmissions.

<br> <br> 

### Project #4: PREDICTING STUDENT ACADEMIC PERFORMANCE IN THE DIGITAL AGE

Business description: The Australian Curriculum, Assessment and Reporting Authority (ACARA) has requested data science services to investigate the relationship between student performance and a range of demographic, environmental and behavioural factors. Specifically, ACARA aims to explore the influence of access to digital devices and educational resources, attention fragmentation, sleep behaviours and demographic characteristics on academic achievement. The findings are intended to provide insights that support evidence-based educational strategies and improve student learning outcomes.

Goal: To investigate the relationships between digital device use, access to educational resources, attention fragmentation and sleep behaviours, and student performance, and identify which factors are the strongest predictors of academic achievement.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Student Academic Performance](https://github.com/mkanki/STUDENT_ACADEMIC_PERFORMANCE.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Regression | Multiple Linear Regression, Random Forest, Boosting  | Synthetic Data|

Project Outcome: 
Important predictors may not have been captured in the dataset - home life, family factors, friendship, bullying, mental health conditions, Self-reported sleep, screen time and behavioural information may not accurately reflect actual behaviours., Relationships between variables may involve thresholds, interactions or diminishing effects.
Academic achievement is influenced by factors that are difficult to measure or predict.
Student performance is influenced by many interconnected factors that may not follow straightforward mathematical relationships.

<br> <br> 

### Project #5: GenAI VERSUS HI - A BATTLE OF CREATIVITY

Business description: As generative AI (GenAI) becomes increasingly integrated into our everyday lives and workplaces, an important question emerges: is AI enhancing human creativity, complementing it or potentially diminishing our innate creative capabilities? Researchers from the RMIT Centre for Human-AI Information Environments (CHAI) in Melbourne aim to explore the relationship between human creativity and GenAI using unsupervised machine learning models. This project seeks to provide deeper insights into how AI is changing the way people think, create, learn and solve problems, and what can be done to ensure these relationships remain beneficial.

Goal: To identify distinct behavioural profiles based on individuals' patterns of AI usage, perceptions, reliance and its perceived influence on their creative abilities.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [GenAI versus HI](https://github.com/mkanki/GenAI_VERSUS_HI.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Unsupervised Machine Learning – Clustering | 	K-means clustering, DBSCAN, HDBSCAN| Synthetic Data|

Project Outcome: This analysis explored whether naturally occurring patterns could be identified across AI usage behaviours, attitudes, reliance on AI and perceptions of its impact on creativity using clustering approaches. However, the models did not identify distinct or meaningful clusters within the dataset. The complexity of human behaviour may mean that individuals share characteristics across multiple dimensions, making it difficult to establish clearly defined behavioural segments. Additionally, the variables collected, sample size, feature distributions and data collection methods may not have provided sufficient information to distinguish meaningful behavioural profiles. Consequently, there is insufficient evidence to support the existence of distinct behavioural groups based on individuals' relationships with GenAI within the current dataset.

<br> <br> 

### Project #6: TRUST ME, I’M A DOCTOR (OR AN INFLUENCER): A DATA-DRIVEN INVESTIGATION INTO THE POWER OF PERSUASION AND CONSUMER PURCHASING BEHAVIOUR

Business description: Malvica Health aims to optimise its marketing strategy for a new nutritional supplement, MetaBalance. This project uses A/B testing and statistical analysis to compare the effectiveness of doctor-led and YouTube influencer-led advertisements across consumer engagement, purchasing behaviour and revenue outcomes.

Goal: To identify the most effective marketing approach for MetaBalance by evaluating consumer engagement, purchasing behaviour and revenue performance associated with doctor-led and YouTube influencer-led advertisements.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Malvica Health - marketing MetaBalance](https://github.com/mkanki/MALVICA_HEALTH_AB_TESTING.git) | Python, Pandas, NumPy, SciPy, Matplotlib, Seaborn| A/B Testing | Hypothesis Testing, Two-Sample Statistical Tests, Conversion Rate Analysis, Treatment Effect Estimation| Synthetic Data |

Project Outcome: The results indicate comparable purchase conversion rates and revenue outcomes between the doctor-led and YouTube influencer-led advertising strategies. Despite higher expenditure, the doctor-led campaign did not deliver a meaningful improvement in performance, suggesting that influencer-led advertising may represent a more cost-effective marketing approach. These findings provide Malvica Health with data-driven insights to identify cost-effective advertising strategies, optimise marketing investment decisions, and inform future customer engagement initiatives to support long-term commercial performance.

<br> <br> 

### Project #7: 

Business description: 

Goal: 

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| TBC | TBC| Causal Inference | TBC| TBC|

Project Outcome: 

<br> <br> 

### Project #8: 

Business description: 

Goal: 

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| TBC | TBC| SQL | TBC| TBC|

Project Outcome: 
