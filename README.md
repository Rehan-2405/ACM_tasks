Approach:
I  first imported all the required libraries like numpy,seaborn,matplot,pandas and sklearn.
Then i loaded the required dataset and cleaned it (made it easier for ML).
After that i detected the outliers and removed them since they hinder the calculations.
I then plotted this data i on graphs using matplot and seaborn.
I then added 3 more columns as feature columns.
After which i trained the model with the dataset split into 70% data for training, 15% for testing and 15% for validation.
I put this entire process into a pipeline for the models.
After tunning the models with hyperparameters, i trained the models with the pipelines.
I then compared these models to pick the best one (Random Forest).
After that i found the optimal threshold and evaluated the model.
After i found the model working i gave it new data (test data) and the model has predicted well with very low failure probability.

Setup and how to run: The model can be setup by downloading the required libraries which i mentioned in requirements file. Then create a new jupyter notebook to run the codes. It would be most preferable if the code was ran in same cells as i have made.
Once the setup is made you can run the code by running each cell individually till the last cell where you get the end result.             
Q1 answer: Picking a model only based on accuracy would be wrong as a model that shows no failure can also achieve a high accuracy. So the models are compared using accuracy, precision, recall, F1-score, ROC-AUC, PR-AUC and confusion matrices.
The decision threshold is chosen by maximizing f1-score.best model is selected based on validation PR-AUC.

Q2 answer: we are trying to predict whether a machine will fail or not. we use input features like temperature, rotational speed, torque, tool wear and product type from the dataset to predict. We fixed the problems by data cleaning methonds.

Q3 answer: I made 5 plots to check-Count plot, histogram, heatmap, bar graph and boxplot. We could observe Class imbalance, Operation Condition differences and Product type and feature relationships.
I created 3 new columns- Temperature difference, Mechanical power proxy and Torque wear interaction. Putting all this into a pipeline stops the data from leaking as preprocessing parameters are learned from the training portion only and validation and test data are transformed using the already learned preprocessing parameters so the model wont receive the test data before testing.
