##Результаты работы 5-ти моделей.

#Классификация победетелей раунда CS:GO (CT/T)

**KNN
Baseline:
sktlearn Accuracy: 76%, ROC-AUC 83% 
implemented Accuracy: 77% (выборка 100)

Improved Baseline:
sktlearn Accuracy: 87%, ROC-AUC 93%
implemented Accuracy: 89% (выборка 100)


**Логистическая регрессия
Baseline:
sktlearn Accuracy: 0.7464%
sktlearn ROC-AUC: 0.8403 
implemented Accuracy: 77% (выборка 100) 
implemented ROC-AUC: 0.8478

Improved Baseline:
sktlearn Accuracy: 75.03% ROC-AUC 0.8481
implemented Accuracy: 74.86% (выборка 100), ROC-AUC 0.8479


**Решающее дерево
Baseline:
sktlearn Accuracy: 0.8208 ROC-AUC: 0.8233
implemented Accuracy: 0.7567 ROC-AUC: 0.7575

Improved Baseline:
sktlearn Accuracy: 0.7743 ROC-AUC: 0.8644
implemented Accuracy: 0.7614 ROC-AUC: 0.7627


**Случайный лес
Baseline
sktlearn Accuracy: 0.8772 ROC-AUC: 0.9503 
implemented Accuracy: 0.7572 ROC-AUC: 0.8367

Improved Baseline
sktlearn Accuracy: 0.8291 ROC-AUC: 0.9133 
implemented Accuracy: 0.7607 ROC-AUC: 0.8433


**Градиентный бустинг
Baseline:
sktlearn Accuracy: 0.7616 ROC-AUC: 0.8635 
implemented Accuracy: 0.7314 ROC-AUC: 0.8298

Improved Baseline:
sktlearn Accuracy: 0.7748 ROC-AUC: 0.8751 
implmented Accuracy: 0.7408 ROC-AUC: 0.8444



#Регрессия (Предсказание цены квартиры в Дубае)

**KNN
Baseline:
sktlearn MAE: 665711.92 MAPE: 43.83%
implemented MAPE: 43.83%

Improved Baseline:
sktlearn MAE: 604541.02 MAPE: 31.61%
implemented MAE: 604541.02 MAPE: 31.61%


**Линейная регрессия
Baseline:
sktlearn MAE: 974075.17 MAPE: 72.06% 
implemented MAE: 974075.17 MAPE: 72.06%

Improved Baseline
sktlearn MAE: 611265.30 MAPE: 31.17%

Ridge Regression: MAE: 611171.08, MAPE: 31.17%
Lasso Regression: MAE: 603130.67, MAPE: 30.83%
implemented MAE: 611265.30 MAPE: 31.17%


**Решающее дерево
Baseline:
sktlearn MAE: 498758.48 MAPE: 28.63%
implemented MAE: 571676.66 MAPE: 27.80%


Improved Baseline:
sktlearn MAE: 541934.17 MAPE: 27.07%
implemented MAE: 545699.48, MAPE: 26.87%


**Случайный лес
Baseline
sktlearn MAE: 463162.42 MAPE: 23.90% 
implemented MAE: 485037.31 MAPE: 23.99%

Improved Baseline
sktlearn MAE: 453718.89 MAPE: 21.12% 
implemented MAE: 456427.43, MAPE: 21.15%


**Градиентный бустинг
Baseline
sktlearn MAE: 480506.98 MAPE: 27.44% 
implemented MAE: 740693.17 MAPE: 38.28%

Improved Baseline
sktlearn MAE: 435558.01 MAPE: 19.05% 
implemented MAE: 500338.03 MAPE: 21.62%