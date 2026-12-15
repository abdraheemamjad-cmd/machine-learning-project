# Machine Learning Course Project — Regression & Classification

مشروع مادة تعلم الآلة (Machine Learning) يتضمن بناء وتقييم نموذجين باستخدام مجموعات البيانات المعتمدة في المساق:
1. **نموذج الانحدار (Regression):** التنبؤ بدرجات الطلاب (`Marks`) بناءً على ساعات الدراسة ومعدل الطالب (`data/Study_Hours_vs_Marks_Dataset.csv`).
2. **نموذج التصنيف (Classification):** التنبؤ باحتمالية انسحاب عملاء الاتصالات (`Churn`) باستخدام بيانات **IBM Telecom Customer Churn** (`data/ibm_telecom_customer_churn.csv`).

---

## 📁 هيكل المشروع (Project Structure)

```text
ml-course-project/
├── data/
│   ├── Study_Hours_vs_Marks_Dataset.csv  # Regression dataset (30 rows, 3 columns)
│   └── ibm_telecom_customer_churn.csv    # Classification dataset (7,043 rows, 21 columns)
├── 01_Regression_Model.ipynb             # Complete Regression workflow & evaluation
├── 02_Classification_Model.ipynb         # Complete Classification workflow & evaluation
├── requirements.txt                      # Python dependencies
├── PRESENTATION_GUIDE.md                 # Arabic talking points for Microsoft Teams recording
└── README.md                             # Project documentation
```

---

## 📊 النماذج ومجموعات البيانات (Datasets & Models)

### 1. نموذج الانحدار (`01_Regression_Model.ipynb`)
- **Dataset:** Study Hours vs Marks (`data/Study_Hours_vs_Marks_Dataset.csv`) — 30 سجل، 3 أعمدة (`Study Hours`, `Student Average`, `Marks`).
- **Target Variable:** `Marks` (قيمة عددية مستمرة تمثل الدرجة النهائية للطالب).
- **Models Compared:**
  - Linear Regression
  - Random Forest Regressor
  - Gradient Boosting Regressor
- **Evaluation Metrics:** MAE, RMSE, $R^2$ Score.

### 2. نموذج التصنيف (`02_Classification_Model.ipynb`)
- **Dataset:** IBM Telecom Customer Churn (`data/ibm_telecom_customer_churn.csv`) — 7,043 سجل، 21 عموداً.
- **Target Variable:** `Churn` (تصنيف ثنائي: `Yes` / `No`).
- **Models Compared:**
  - Logistic Regression
  - Random Forest Classifier
  - Gradient Boosting Classifier
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-Score, ROC-AUC, Confusion Matrix.

---

## 🚀 طريقة التشغيل محلياً في VS Code (Local Setup)

1. افتح مجلد المشروع في **VS Code**.
2. تأكد من تثبيت المكتبات المطلوبة:
   ```bash
   pip install -r requirements.txt
   ```
3. افتح ملف `01_Regression_Model.ipynb` ثم `02_Classification_Model.ipynb`.
4. اختر Python Kernel (**Python 3.12.10**) واضغط **Run All**.
