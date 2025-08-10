### **Student Performance Prediction**





### **Project Description:** 

**This project predicts students’ academic performance based on various demographic, social, and school-related factors from the UCI Student Performance dataset. Specifically, it focuses on predicting the final exam scores for Maths students, as the dataset provides separate data for Maths and Portuguese subjects. Using machine learning models, the project analyzes how features such as study time, family background, and previous grades influence the final Maths exam scores. The workflow includes data cleaning, exploratory analysis, model training, and evaluation using accuracy and error metrics to assess prediction quality.**



### 

### **Dataset Used:** 

**The project uses the UCI Student Performance Dataset from the UCI Machine Learning Repository. (https://archive.ics.uci.edu/dataset/320/student+performance)**





### **Requirements and Dependencies:** 

**Make sure to install the following Python libraries to run this project:**

* **pandas**
* **numpy**
* **matplotlib**
* **seaborn**
* **scikit-learn**



**you can install them by running :**



**pip install pandas numpy matplotlib seaborn scikit-learn**





### **How to run:**

* **Clone this repository to your local machine**
* **Navigate to the project folder**
* **(Optional) It’s recommended to create and activate a virtual environment**
* **Install the required dependencies**
* **Run the math\_prediction.ipynb notebook**



### **Project Workflow:**

* **The project begins with exploratory data analysis (EDA), including histograms for numerical features and boxplots for categorical features. Notably, due to the dataset's indication of a strong correlation between first period grade (G1), second period grade (G2), and the final grade (G3), which is the target, scatter plots of G1 vs G3 and G2 vs G3 are created.**
* **From boxplots, it is observed that the weekend alcohol consumption (Walc) and workday alcohol consumption (Dalc) features have little to no correlation with G3. We combine these into a single feature, alc\_total, representing total alcohol consumption. However, further analysis shows this combined feature remains largely irrelevant, so it is dropped.**
* **Next, parental education features: mother's education (Medu) and father's education (Fedu) are considered for feature engineering. We test combined parental education (Medu + Fedu), mean parental education ((Medu + Fedu) / 2), and the maximum of the two via GridSearchCV to determine which correlates best with G3. Results show keeping them separate yields the strongest correlation.**
* **We build a preprocessing pipeline that:**
* 
**&nbsp;	1) One-hot encodes all categorical attributes**

	**2) Drops the Walc and Dalc columns**

	**3) Tests various parental education combinations**

	**4) Standard scales numerical attributes**

* **Finally, a simple linear regression model is trained on the processed data.**





### **Results:**

* **Training Root Mean Squared Error (RMSE):  1.9096189592905204**
* **Testing Root Mean Squared Error (RMSE): 2.371327918972372**



**Since the final grade (G3) is scored out of 20, an RMSE of about 2 means the model’s predictions are, on average, off by roughly 2 marks. This indicates that the model performs reasonably well at estimating students’ final Maths exam scores, capturing most of the important trends in the data with only a small average error.**



