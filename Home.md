Welcome to the stock prediction wiki!
Wiki Report: Stock Prediction Model (v0.1) - Understanding and Setup
This wiki report provides an overview of the steps to set up and understand the Stock Prediction Model (v0.1). The model is built using Python, various libraries, and machine learning techniques to predict stock prices.
Environment Setup
Step 1: Download Python
1.	Visit the official Python website at https://www.python.org/downloads/.
2.	Download the latest version of Python for your operating system.
Step 2: Setup Environment Variables
1.	After installing Python, add Python's installation directory to your system's PATH environment variable.
2.	Create a new environment variable named "PYTHON_HOME" and set its value to the Python installation directory.
Using Virtual Environment
Step 1: Install and Activate Virtual Environment
1.	Open a command prompt or terminal.
2.	Install the virtualenv package by running: pip install virtualenv.
3.	Navigate to the stock-prediction project directory (v0.1) using the cd command.
4.	Create a new virtual environment.
5.	Activate the virtual environment.
Step 2: Install Packages
1.	Create requirements.txt based on require packages.
2.	While the virtual environment is active, install the required packages from the requirements.txt file using the command: pip install -r requirements.txt.
Step 3: Deactivate Virtual Environment
1.	To deactivate the virtual environment, simply run: deactivate.
Understanding the Stock Prediction Model (v0.1)
The stock prediction model utilizes various libraries and techniques to predict stock prices. Here's an overview of its main components:
Imports
The model relies on several Python libraries.
1.	Numpy for numerical operations 
2.	Matplotlib for visualization 
3.	Pandas for data manipulation
4.	Pandas_datareader for retrieving historical stock prices data for any given symbol within the specified date range. 
5.	Datatime for working with dates. 
6.	TensorFlow for building machine learing models. 
7.	Yfinance for fetching stock data. 
8.	Tensorflow.keras.models/layer for building neural network .

Load Data
The model downloads historical stock price data for a given company (TSLA in this case) from a specified period using the Yahoo Finance API.
Prepare Data
The data is prepared for training the model. This involves scaling the raw stock price data and creating training samples for the neural network. The closing prices are normalized to the range (0, 1), and sequences of historical data are created.
Build the Model
The model architecture is established using the TensorFlow library. It uses LSTM (Long Short-Term Memory) layers for time-series prediction. The model is compiled with an optimizer and loss function.
Test the Model Accuracy
The model's accuracy is tested on existing data. The test data is loaded, and the model's performance is evaluated based on how well it predicts historical stock prices.
Make Predictions on Test Data
The model makes predictions on test data and visualizes the results. Historical data sequences are prepared, reshaped, and fed into the model for prediction. The predicted and actual stock prices are plotted for comparison.
Predict Next Day's Price
The model predicts the next day's stock price based on the most recent historical data. The recent data sequence is prepared, reshaped, and used as input for the model. The predicted price is then inverse-transformed to the original price scale.
This report provides an overview of setting up and understanding the Stock Prediction Model (v0.1). It covers the environment setup, installation of required packages, and a breakdown of key components of the model's functionality.
Code explanation Sections
Here is the explanation of key code segments used in the model:
1. Building model 
model_inputs = model_inputs.reshape(-1, 1)
It is used to reshape the model_inputs array. To transform the 1D array of historical closing prices into a 2D array
•	model_inputs: This is an array containing the historical closing prices that were used as input for the model.
•	.reshape(-1, 1): This method is used to reshape the array. The -1 indicates that the size of that dimension should be inferred based on the length of the array, and 1 indicates that the resulting array should have 1 column.

2. Make prediction on test data
x_test = []
for x in range(PREDICTION_DAYS, len(model_inputs)):
    x_test.append(model_inputs[x - PREDICTION_DAYS:x, 0])

x_test = np.array(x_test)
x_test = np.reshape(x_test, (x_test.shape[0], x_test.shape[1], 1))
IT prepares the x_test data by extracting segments of historical data, reshaping them to match the input shape expected by the LSTM model, and making them ready for prediction. Each segment corresponds to a set of PREDICTION_DAYS historical closing prices, which the trained model will use to predict the next closing price.
1.	Initialize an empty list x_test to hold the sequences of historical data.
2.	Using a loop that starts from PREDICTION_DAYS and goes up to the length of model_inputs, extract sequences of historical data:
•	In each iteration, x represents the current index.
•	The sequence of data is extracted from model_inputs using slicing. The starting index is x - PREDICTION_DAYS, and the ending index is x.
•	From each sequence, only the first column (closing prices) is selected, denoted by the index [0].
3.	Convert the list of sequences x_test into a NumPy array.
4.	Reshape the x_test array to match the input shape expected by the LSTM model: The shape (x_test.shape[0], x_test.shape[1], 1) signifies (batch_size, time_steps, features=1) for the LSTM model input.

3. Predict next day
real_data = [model_inputs[len(model_inputs) - PREDICTION_DAYS:, 0]]
real_data = np.array(real_data)
real_data = np.reshape(real_data, (real_data.shape[0], real_data.shape[1], 1))

prediction = model.predict(real_data)
prediction = scaler.inverse_transform(prediction)
print(f"Prediction: {prediction}")

1. Extract the most recent sequence of historical data for which you want to predict the next day's stock price:
•	real_data is initialized as a list containing the last PREDICTION_DAYS closing prices from model_inputs.
•	It is then converted into a NumPy array.
2. Reshape the real_data array to match the input shape expected by the LSTM model:
•	The shape (real_data.shape[0], real_data.shape[1], 1) signifies (batch_size, time_steps, features=1) for the LSTM model input.
3. Use the trained LSTM model to predict the next day's stock price:
•	prediction is obtained by using the model.predict() function with the real_data as input.
4. Inverse-transform the predicted values back to the original scale:
•	Since the predicted values were scaled before being fed into the model, you need to reverse this scaling to obtain meaningful predictions in the original price range. This is done using the scaler.inverse_transform() function.

Code Testing
Start with setup for both V0.1 and P1: Setup virtual environment and install requirement packages (at requirement.txt)
At the end of both V0.1 and P1 testing: deactivate the virtual environment.
V0.1 Steps 
2. Open and run stock_prediction using visual studio code  
3. Training process 
[Figure 1: V0.1 training]
 
4. Result 
[Figure2: V0.1 result]
 
P1 Steps 
1. Open and run training using.py visual studio code
[Figure 3: P1 training]
 
2. Open and run testing.py
[Figure 4: P1 result]

 

Bonus task
Steps
1. Download p2 and add it to folder.
2. Follow steps in readme.md
3. I did not have bash setup in my computer, so I used the method I mention in Using Virtual Environment. Also, I can manually do the steps in init.sh
[Figure 5 and 6: Success setup of virtual]
  
4. Install Requirement.txt. Note: is not provide here, so I used the one used for p1and include other package need.
5. Prepare dataset download dataset
[Figure 8: Process]
python runallfromlist.py tw50.csv 20 50

6. Prepare dataset Generate the final dataset
With mpl_finance only or with mplfinance or only. 
python generatebigdata.py dataset 20_50 bigdata_20_50
 
mpl_finance installed will encounter another error. 
 
7. Build the model
python myDeepCNN.py -i dataset/bigdata_20_50
 
 
ConfigProto are not provide in TensorFlow 2.0 version or later. Unable to found why to install older version.  

