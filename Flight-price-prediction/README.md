This project estimates flight ticket prices using historical data such as
airline, source, destination, travel date, journey duration, and number of stops.
I cleaned the data, explored fare patterns, and compared Linear Regression,
Decision Tree, Random Forest, and Gradient Boosting.

**Random Forest** had the lowest validation RMSE. After refitting it on the
combined training and validation data, its predictions on the held-out test
set missed by **₹678.36 on average (MAE)**. The notebook also includes an example
that estimates a fare for a given itinerary.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, and Jupyter Notebook.
