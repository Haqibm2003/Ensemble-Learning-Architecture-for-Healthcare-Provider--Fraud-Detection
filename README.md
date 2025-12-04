**Ensemble Learning Architecture for Healthcare Provider
 Fraud Detection: Comparative Analysis of Gradient
 Boosting, Random Forest, and Stacking Meta-Learning**

  Healthcare provider fraud represents one of the most significant challenges confronting modern insurance systems,
 generating estimated losses exceeding $300 billion annually. Traditional fraud detection methodologies demonstrate
 limited effectiveness in capturing complex patterns inherent in high-dimensional healthcare claims datasets. This
 research develops and rigorously validates an ensemble learning framework combining gradient boosting algorithms
 (XGBoost, LightGBM, CatBoost), tree-based ensemble methods (Random Forest), and stacking meta-learning
 architectures for provider-level fraud detection. Comprehensive evaluation on 138,556 Medicare beneficiary records and
 558,211 claims from 5,410 healthcare providers demonstrates that the stacking ensemble achieves 91.87% accuracy,
 58.10% F1-score, 0.9095 ROC-AUC, substantially outperforming individual gradient boosting models and classical
 baselines. The stacking ensemble combines predictions from five base learners (XGBoost 88.17%, LightGBM 90.94%,
 CatBoost 83.36%, Random Forest 90.94%, Logistic Regression 87.80%) through a meta-learner architecture, achieving
 superior generalization through ensemble diversity. Feature importance analysis reveals financial metrics (reimbursement
 concentration) account for 26.64% of primary discriminators. The system demonstrates practical deployment capability
 with 58.71-second training time, enabling operational healthcare environments to implement automated fraud detection
 with quantifiable economic benefits of $2.7M annual savings. This research contributes through demonstrating stacking
 ensemble superiority in healthcare fraud detection on real-world tabular datasets, provides practitioners with
 implementation guidelines and comparative benchmarks, and establishes performance validation across multiple
 ensemble architectures.
