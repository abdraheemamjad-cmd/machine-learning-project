# Machine Learning Course Project — Regression & Classification

* **اسم الطالب (Student Name):** Abdraheem Amjad
* **الرقم الجامعي (University ID):** `[أدخل رقمك الجامعي هنا]`
* **رابط مستودع GitHub:** https://github.com/abdraheemamjad-cmd/machine-learning-project
* **رابط الفيديو المسجل (Microsoft Teams):** `[أضف رابط الفيديو بعد التسجيل هنا]`

---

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
├── 01_Regression_Model.ipynb             # Complete Regression workflow, formulas, CV & evaluation
├── 02_Classification_Model.ipynb         # Complete Classification workflow, balanced Recall, ROC & evaluation
├── requirements.txt                      # Python dependencies (tested with pandas 3.1.2 & scikit-learn 1.10.0)
├── PRESENTATION_GUIDE.md                 # Detailed Arabic talking points for Microsoft Teams recording
└── README.md                             # Project documentation
```

---

## 📊 النماذج ومجموعات البيانات (Datasets & Models)

### 1. نموذج الانحدار (`01_Regression_Model.ipynb`)
- **Dataset:** Study Hours vs Marks (`data/Study_Hours_vs_Marks_Dataset.csv`) — 30 سجل، 3 أعمدة (`Study Hours`, `Student Average`, `Marks`).
- **Target Variable:** `Marks` (قيمة عددية مستمرة).
- **Key Highlights:** إثبات أن البيانات خالية من الضجيج وتتبع المعادلة `10 * Study Hours + 0.2 * Student Average + 40`، إضافة **5-Fold Cross-Validation**، مقارنة أداء التدريب والاختبار لرصد Overfitting، وشرح دالة التكلفة **MSE** وآلية **Gradient Descent** ومعادلات `MAE` و`RMSE` و$R^2$.

### 2. نموذج التصنيف (`02_Classification_Model.ipynb`)
- **Dataset:** IBM Telecom Customer Churn (`data/ibm_telecom_customer_churn.csv`) — 7,043 سجل، 21 عموداً.
- **Target Variable:** `Churn` (`Yes` / `No`).
- **Key Highlights:** تعويض `TotalCharges` المفقودة بـ `0` لأن جميعها لعملاء `tenure == 0`، استخدام `class_weight="balanced"` لرفع **Recall**، شرح **Sigmoid** و**Log Loss**، تفسير **Confusion Matrix** (`TP/FP/TN/FN`)، شرح **ROC-AUC** وعتبة التصنيف، وتحليل **Feature Importance** ومعاملات الانحدار اللوجستي.

---

## 🚀 طريقة التشغيل محلياً في VS Code (Local Setup)

1. افتح مجلد المشروع في **VS Code**.
2. تأكد من تثبيت المكتبات المطلوبة (`pandas>=2.0.0` متوافق مع pandas 2.x و3.x):
   ```bash
   pip install -r requirements.txt
   ```
3. افتح ملف `01_Regression_Model.ipynb` ثم `02_Classification_Model.ipynb`.
4. اختر Python Kernel (**Python 3.12.10**) واضغط **Run All**.
