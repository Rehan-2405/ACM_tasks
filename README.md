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
