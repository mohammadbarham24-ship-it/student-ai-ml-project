# Student GenAI Impact — Machine Learning Project (Regression & Classification)

مشروع تعلم آلة متكامل (Supervised Learning) يدرس أثر استخدام أدوات الذكاء الاصطناعي التوليدي على التحصيل الأكاديمي ومستوى الإرهاق لدى `50,000` طالب جامعي، ويتضمن نموذجين إلزاميين:

1. **نموذج الانحدار (`01_Regression_Post_Semester_GPA.ipynb`):** التنبؤ بالمعدل الفصلي النهائي (`Post_Semester_GPA`) مع تحليل إضافي للتغير في المعدل (`GPA_Change`) ومنحنى **Inverted-U** لساعات الذكاء الاصطناعي.
2. **نموذج التصنيف (`02_Classification_High_Burnout.ipynb`):** نظام إنذار مبكر (Binary Classification) لرصد الطلبة ذوي خطر الإرهاق الأكاديمي العالي (`High Burnout Risk`)، مع مقارنة إضافية للتصنيف الثلاثي (`Low / Medium / High`).

---

## 📁 هيكل المستودع (Repository Structure)

```text
student-ai-ml-project/
├── data/
│   └── ai_student_impact_dataset.csv
├── 01_Regression_Post_Semester_GPA.ipynb
├── 02_Classification_High_Burnout.ipynb
├── VIDEO_TALKING_POINTS_AR.md
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 📊 ملخص النتائج الفعلية (Test Set: 10,000 Students)

### 1) نموذج الانحدار — `Post_Semester_GPA`
| Model | MSE | RMSE | MAE | R² |
| :--- | :---: | :---: | :---: | :---: |
| 0. Baseline (`Post = Pre`) | 0.0767 | 0.2769 | 0.2316 | 0.6824 |
| 1. Linear Regression (OLS) | 0.0254 | 0.1594 | 0.1249 | 0.8948 |
| 2. Polynomial (deg=2) + Ridge | 0.0214 | 0.1464 | 0.1166 | 0.9112 |
| 3. Random Forest Regressor | 0.0232 | 0.1523 | 0.1184 | 0.9040 |
| **4. HistGradientBoosting (Clipped [1.0, 4.0])** | **0.0204** | **0.1429** | **0.1121** | **0.9154** |

* **تحليل إضافي (`GPA_Change = Post - Pre`):** Linear Regression حقق `R² = 0.2610` بينما حقق HistGradientBoosting **`R² = 0.4165`** بسبب التقاط العلاقة غير الخطية (Inverted-U) لساعات الـ AI.
* **التحقق المتقاطع (5-Fold CV):** HGB حقق `R² = 0.9140 ± 0.0019` و`RMSE = 0.1456 ± 0.0008`.

### 2) نموذج التصنيف — `High Burnout Risk` (Binary Early Warning)
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | Log-Loss |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 0. Dummy Baseline (Most Freq) | 0.7503 | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 8.6243 |
| 1. Logistic Regression (Default, t=0.50) | 0.8123 | 0.7243 | 0.4009 | 0.5161 | 0.7993 | 0.4346 |
| 2. Logistic Regression (Balanced, t=0.50) | 0.7530 | 0.5041 | 0.6616 | 0.5722 | 0.7994 | 0.5294 |
| 3. Random Forest (Balanced, t=0.50) | 0.7666 | 0.5274 | 0.6284 | 0.5735 | 0.7985 | 0.5169 |
| 4. HistGradientBoosting (Default, t=0.50) | 0.8132 | 0.7138 | 0.4205 | 0.5292 | 0.8001 | 0.4344 |
| **4b. HistGradientBoosting (Tuned, t=0.30)** | **0.7815** | **0.5571** | **0.6095** | **0.5821** | **0.8001** | **0.4344** |

* **مقارنة 3 فئات (Bonus):** `Accuracy ≈ 0.53–0.54` و`OvR AUC ≈ 0.71`، مما يثبت أن التركيز على فئة الخطر العالي كثنائية أنسب عملياً.

---

## ⚙️ طريقة التشغيل محلياً عبر VS Code

1. ملف البيانات موجود مسبقاً في `data/ai_student_impact_dataset.csv`.
2. أنشئ بيئة افتراضية وثبّت المكتبات:
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. افتح المجلد داخل **VS Code** وشغّل ملفي `.ipynb` بالترتيب.

---

> ملاحظة: النتائج قابلة للتكرار (`random_state=42`)، وقد يظهر فرق بسيط جداً في الخانة الثالثة أو الرابعة بعد الفاصلة عند اختلاف إصدار `scikit-learn`.

---

(https://drive.google.com/file/d/12pJib24-QALmsX8AWEJNF9BkFjqG2mlf/view?usp=drive_link)
