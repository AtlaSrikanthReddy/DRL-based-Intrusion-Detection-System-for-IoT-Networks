Stepwise Procedure to Execute the DRL IDS
Project
1. Install Python and Prerequisites
• Install Python 3.9 or above
• Open Command Prompt or Terminal
• Verify using python --version and pip --version
2. Create Project Folder and Download Dataset
• Create DRL_IDS_Project folder
• Create Data subfolder
• Download UNSW_NB15 dataset
• Place training and testing CSV files inside Data folder
3. Install Required Libraries
• Install numpy, pandas, scikit-learn, torch, stable-baselines3, gym, matplotlib, seaborn, streamlit
• Use pip install or requirements.txt
4. Open Jupyter Notebook
• Install notebook using pip
• Launch using jupyter notebook
• Open model_training.ipynb
5. Load Dataset
• Import libraries
• Load training and testing CSV files
• Merge datasets
6. Data Preprocessing
• Drop unnecessary columns
• Split features and labels
• Apply encoding
• Train-test split
• Scale features
7. Create Gym Environment
• Define IDSMDPEnv
• Wrap using DummyVecEnv
8. Train PPO Model
• Define model parameters
• Train using training data
• Save trained model
9. Save Artifacts
• Save scaler as scaler.pt
• Save feature columns as features.pt
10. Evaluate Model
• Calculate accuracy, precision, recall, F1-score
• Display results
11. Run Streamlit App
• Ensure required files are present
• Run using streamlit run app.py
• Open in browser
12. Use Application
• Upload CSV file
• Select row
• Click predict
• View results
13. View Output
• Prediction (Normal or Attack)
• Confidence score
• Probability chart
Common Errors
• Install missing modules
• Check dataset path
• Fix port issue
