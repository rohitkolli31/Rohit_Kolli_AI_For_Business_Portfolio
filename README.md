# Applied AI Solutions for Business and Technology<br>

## Rohit Kolli<br>

---

## Reflection

### What I learned across all modules<br>

* **Module 1 (Machine Learning Review):** A full ML project has many steps before the model: splitting the data, cleaning it, building a pipeline and tuning. A Decision Tree had zero error on the training data but did badly on new data, so I learned not to trust training scores.<br>
* **Module 2 (Classification):** Accuracy alone can fool you. My SGD classifier had about 95% accuracy, but a dummy model that always says "not 5" got about 90%. The confusion matrix showed 687 false positives and 1,891 false negatives for the 5 detector (precision 0.837, recall 0.651, F1 0.733).<br>
* **Module 3 (Support Vector Machines):** Scaling the features is very important. My LinearSVC would not converge until I scaled the data, and then accuracy went from 91.0% to 97.7%. The tuned RBF SVM reached 97.8% on the test set.<br>
* **Module 4 (Decision Trees):** A tuned tree got 85.95%, but 1,000 weak trees voting together got 87.3%. Many simple models can beat one careful model.<br>
* **Module 5 (Dimensionality Reduction):** PCA does not always help. It made SGDClassifier about 4 times faster (2 min 16 s to 33 s) and more accurate (87.4% to 89.59%), but it made the Random Forest slower (44 s to 2 min 13 s) and less accurate (97.05% to 94.88%).<br>
* **Module 6 (Neural Networks):** I learned how to pick a learning rate by watching the loss, and how early stopping and checkpoints keep the best model. My network reached 97.7% test accuracy on MNIST.<br>
* **Module 7 (NLP):** Text has to be cleaned and turned into numbers before a model can use it. My spam classifier got about 99% accuracy, and class weights helped because spam is much rarer than normal messages.<br>

### Skills I developed<br>

* Data preprocessing: imputing missing values, encoding, scaling, stratified splitting, tokenizing, removing stopwords, stemming and Bag-of-Words<br>
* Model tuning: grid search, randomized search, cross-validation, learning-rate search, early stopping, dropout and class weights<br>
* Model evaluation: confusion matrix, precision, recall, F1-score, ROC-AUC and RMSE<br>
* Visualization: decision boundaries, ROC curves, t-SNE and PCA plots, training curves, TensorBoard, Graphviz diagrams and an interactive spam checker<br>

### How these projects prepare me for real-world ML tasks<br>

These projects showed me the whole process of an ML task, from raw data to a tested model. I practiced splitting data properly, building pipelines, comparing models and checking results on data the model has never seen.<br>
They also taught me to think about which mistakes cost more, like blocking a real message in a spam filter or missing a risky loan, so I can pick the right metric. The business examples I worked on, like credit risk, fraud detection, churn and demand forecasting, are real problems that companies need to solve.<br>

---

## AI Statement

I used **Google Gemini** as a tutor and coding helper during these projects, but I ran and checked everything myself.<br>
In the classification project it helped me write the Python code for the digit 3 classifier, including cross-validation and the evaluation metrics, so I could spend my time understanding the confusion matrix, precision, recall, F1 and ROC-AUC. In the SVM project it explained feature scaling, kernels and hyperparameters in simple words and helped me fix coding issues.<br>
In the decision tree project it helped me write clean code, fix matplotlib plots, build the 1,000-tree majority vote and explain the bias-variance trade-off. In the dimensionality reduction project it helped me understand how different algorithms interact with PCA and kept my code running without errors.<br>
In the neural network project it helped me fix errors, draw the network and get TensorBoard to load. In the NLP project I used it for the extra parts beyond the question, namely the class weights and the chart of top terms per class, along with a few code fixes, choosing colors for the visuals and understanding some concepts.<br>

---

## Projects Completed

Projects completed in this course:<br>

* Project 1 Chapter 1: Machine Learning Review<br>
* Project 2 Chapter 3: Classification<br>
* Project 3 Chapter 5: Support Vector Machines<br>
* Project 4 Chapter 6: Decision Trees<br>
* Project 5 Chapter 8: Dimensionality Reduction<br>
* Project 6 Chapter 10: Artificial Neural Networks<br>
* Project 7 Chapter 16: Natural Language Processing<br>

---

## Link to the Project Notebooks

* [Link to Project on Google](https://drive.google.com/drive/folders/1QhxvPovqBgFSCMievmqbNe1pf8Hh-RuN?usp=sharing)<br>
