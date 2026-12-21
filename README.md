## 🧠 Projects: Data Science – Machine learning
Welcome to my data science portfolio!

Disclaimer: These are independent research projects developed for educational and portfolio purposes. It is not affiliated with, commissioned by or endorsed by any university, research institution or external organisation.
<br> 

### Project #1: DECODING HEART DISEASE PREDICTION: EXPLORING MULTIFACTORIAL RISK FACTORS THROUGH MACHINE LEARNING

Business description: The International Heart Health Institute (IHHI) has approached our data science team to investigate the potential of machine learning to improve the early detection of heart disease using both traditional and non-traditional risk factors, including medical records, lifestyle and sleep health, genetic predispositions, and nutrition.

Goal: To evaluate a supervised machine learning model that predicts the likelihood of heart disease based on health and lifestyle indicators, and to assess its viability as an early detection support tool for healthcare professionals.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Heart Disease Prediction](https://github.com/mkanki/HEART_DISEASE_PREDICTION.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Classification | 	Decision Tree, Bagging | Synthetic Data|

Project Outcome: A series of classification models were evaluated to investigate their ability to predict heart disease risk. The results suggest that machine learning has the potential to identify patterns associated with early heart disease based on traditional and non-traditional risk factors. However, further improvements, such as incorporating larger and more diverse population-based datasets, addressing class imbalance, and exploring alternative machine learning algorithms, are required to improve predictive performance, reliability, and generalisability to support practical application.

<br> <br> 

### Project #2: EARLY DIABETES RISK PREDICTION IN HIGH-BURDEN COUNTRIES: A COMPARATIVE ANALYSIS OF CLASSIFICATION MODELS

Business description: The potential applications of machine learning for the early prediction of diabetes have expanded over the past decade. However, the Global Diabetes Prevention Alliance (GDPA) recognises that many existing predictive models have predominantly been developed using data from Western and European populations. To address this population underrepresentation bias, our team of data scientists investigated early diabetes risk prediction across 10 countries with a high burden of diabetes, including India, Brazil, Mexico and Egypt.

Goal: To evaluate the performance of different machine learning classification algorithms and a meta-model in predicting diabetes risk across the 10 countries with the highest diabetes burden. Additionally, to investigate a range of traditional and non-traditional risk factors to develop a more inclusive and generalisable approach to predicting diabetes risk and supporting earlier intervention across diverse populations.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Diabetes risk prediction](https://github.com/mkanki/DIABETES_PREDICTION.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Classification | 	Decision Tree, Random Forest, SVM, KNN, Stacking | Synthetic Data|

Project Outcome: Of the four machine learning classification algorithms evaluated, Support Vector Machine (SVM) demonstrated the strongest overall predictive performance across the classification metrics. Model performance was further improved through stacking, highlighting the potential benefits of developing a meta-model to improve diabetes risk prediction. Several factors were identified as being associated with diabetes outcomes, including physical activity indicators, HbA1c levels, age, fat mass, body fat percentage, genetic predisposition and blood pressure. However, several non-traditional risk factors, including dietary habits, socioeconomic circumstances and environmental factors, were not identified as significant predictors of diabetes outcomes within the evaluated models. This highlights the need for further investigation into the potential contribution of these factors and whether their predictive value may be influenced by dataset limitations, measurement methods or interactions with other risk factors.

<br> <br> 

### Project #3: THE 30-DAY CHALLENGE: UNCOVERING WHO IS AT RISK OF HOSPITAL READMISSION AND WHY

Business description: This project investigates the use of machine learning to predict patient readmission within 30 days of hospital discharge, and to identify which key demographic factors and health indicators are contributing most to readmission.

Goal: To optimise a machine learning classification model to predict the risk of hospital readmission within 30 days of discharge and identify the demographic and clinical characteristics associated with a higher risk of readmission.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Hospital Readmission Risk](https://github.com/mkanki/HOSPITAL_READMISSION_RISK.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Classification | Logistic regression, Random forest, Boosting | Kaggle Dataset|

Project Outcome: Although multiple iterations of supervised classification models were tuned and tested, this investigation did not produce a model capable of reliably predicting 30-day hospital readmissions. Alternative machine learning algorithms, diverse datasets, and additional clinical, demographic and behavioural variables should be tested to improve predictive performance and model generalisability. Further research is also required before machine learning can reliably support clinical decision-making, particularly in relation to discharge planning and the prevention of avoidable hospital readmissions.

<br> <br> 

### Project #4: PREDICTING STUDENT ACADEMIC PERFORMANCE IN THE DIGITAL AGE

Business description: This independent data science project investigates the relationship between student performance and a range of demographic, environmental and behavioural factors. Specifically, the analysis explores the influence of access to digital devices and educational resources, attention fragmentation, sleep behaviours and demographic characteristics on academic achievement. The findings are intended to provide insights that support evidence-based educational strategies and improve student learning outcomes.

Goal: To investigate the relationships between digital device use, access to educational resources, attention fragmentation and sleep behaviours, and student performance, and identify which factors are the strongest predictors of academic achievement.

| Project | Tools & Libraries | Project Type  | Algorithms | Data Source |
| --- | --- | --- | --- | --- |
| [Student Academic Performance](https://github.com/mkanki/STUDENT_ACADEMIC_PERFORMANCE.git) | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn | Supervised Machine Learning – Regression | Multiple Linear Regression, Random Forest, Boosting  | Synthetic Data|

Project Outcome: Linear and non-linear models were developed and evaluated, followed by boosting techniques to improve student performance prediction. However, all approaches produced relatively high prediction errors, with none demonstrating sufficient accuracy or reliability for practical application. These findings highlight the complexity of predicting academic achievement, which is influenced by numerous interconnected factors, some of which can be difficult to measure. While demographic, environmental and behavioural variables provide useful insights, important predictors that were not captured within the available dataset, such as home environment, family circumstances, peer relationships and bullying, may also play an important role in shaping student outcomes. Additionally, limitations in self-reported information, particularly regarding sleep patterns, screen time and behavioural habits, may have affected the accuracy and reliability of the available predictors.

<br> <br> 

### Project #5: GenAI VERSUS HI - A BATTLE OF CREATIVITY

Business description: As generative AI (GenAI) becomes increasingly integrated into our everyday lives and workplaces, an important question emerges: is AI enhancing human creativity, complementing it or potentially diminishing our innate creative capabilities? This independent data science project explores the relationship between human creativity and GenAI using unsupervised machine learning models. This project seeks to provide deeper insights into how AI is changing the way people think, create, learn and solve problems, and what can be done to ensure these relationships remain beneficial.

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
