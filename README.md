Project: PUBG Winner Prediction

📝 Overview
This project builds a Machine Learning model to predict the final placement (winning probability) of players in a PUBG match. By analyzing in-game metrics like kills, distance traveled, weapons used, and damage dealt, the model helps uncover the key factors that contribute to a "Winner Winner Chicken Dinner."

🛠 Tech Stack
Language: Python
Data Processing: Pandas, NumPy
Visualization: Matplotlib, Seaborn
Machine Learning: Scikit-Learn (Random Forest Regressor)
IDE: Jupyter Notebook

⚙️ Key Steps
Data Preprocessing: Handled massive datasets, cleaned missing player statistics, and normalized game-specific features.
Feature Engineering: Created new features such as total_distance (sum of walk, ride, and swim distance) and kills_per_distance to capture player behavior more accurately.
Exploratory Data Analysis (EDA): Analyzed the correlation between player performance metrics and final placement to identify the most impactful features.
Modeling: Implemented a Random Forest Regressor to predict the winPlacePerc. Random Forest was chosen for its ability to handle complex interactions between game features.
Evaluation: Validated the model using the Mean Absolute Error (MAE) to quantify the prediction accuracy against actual match results.

📈 Insights
High-impact features like killPoints, walkDistance, and weaponsAcquired were strong predictors of a player's final rank.
The model helps in understanding player engagement patterns and game balance.

📂 Project Structure
├── data/               # PUBG match dataset
├── notebooks/          # Full EDA and model training steps
├── models/             # Saved model files
└── README.md           # Documentation

🚀 How to Run

Install dependencies: pip install -r requirements.txt
Run the notebook: PUBG_Winner_Prediction.ipynb
