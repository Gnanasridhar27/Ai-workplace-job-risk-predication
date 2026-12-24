# AI-Based Workplace Job Risk Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting workplace job risk using Machine Learning techniques.

It analyzes employee information, job roles, workplace conditions, technical skills, automation exposure, and AI adoption to predict whether a job may be at risk.

The project uses PyCaret for automated machine learning and Gradio to provide an interactive prediction interface.

## 🎯 Features

- Analyze 10,000 employee records.
- Predict potential workplace job risk.
- Compare multiple classification models using PyCaret.
- Select the best-performing model.
- Evaluate machine learning model performance.
- Interactive prediction interface using Gradio.
- Display prediction status and confidence score.

## 📊 Dataset Information

The dataset contains 10,000 records and 20 columns.

### Dataset Columns

1. worker_id
2. industry
3. job_role
4. region
5. company_size
6. work_mode
7. education
8. experience_years
9. salary_usd_k
10. routine_task_pct
11. creativity_score
12. interpersonal_score
13. tech_skill_score
14. automation_exposure_pct
15. ai_tools_used
16. ai_hours_week
17. ai_training_hours_year
18. company_ai_policy
19. productivity_gain_pct
20. job_at_risk

### Target Variable

- 0 – Job not classified as at risk.
- 1 – Job classified as at risk.

## 🛠️ Technologies Used

- Python
- Pandas
- PyCaret
- Machine Learning
- Gradio
- Jupyter Notebook

## ⚙️ Installation

Install the required libraries:

```bash
pip install pandas pycaret gradio jupyter
```

## ▶️ How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook.
3. Keep the CSV dataset in the same project folder.
4. Update the dataset loading path if necessary.
5. Run the notebook cells in order.
6. Train and evaluate the classification model.
7. Launch the Gradio interface.
8. Enter employee and workplace details to get a prediction.

## 🔍 Machine Learning Process

1. Load the workplace job risk dataset.
2. Prepare the dataset for classification.
3. Configure PyCaret classification.
4. Compare different machine learning models.
5. Select the best-performing model.
6. Evaluate the selected model.
7. Generate predictions using employee details.
8. Display results through Gradio.

## 📂 Project Structure

```text
AI-Workplace-Job-Risk-Prediction/
│
├── Ai workplace job risk predication.ipynb
├── ai_workplace_job_risk.csv
└── README.md
```

## 📈 Expected Output

The application predicts workplace job risk and displays one of the following:

- Safe
- At Risk

It also displays a prediction confidence score.

## 👨‍💻 Author

**Gnanasridhar N**

## 📄 License

This project is developed for educational and learning purposes.
