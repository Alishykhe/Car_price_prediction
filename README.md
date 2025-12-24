# Car Resale Price Prediction

A machine learning web application that predicts car resale prices using Random Forest regression. Built with Flask and scikit-learn, this project achieves 92% accuracy in price predictions.

## Project Overview

This application uses a Random Forest Regressor trained on 50,000 car sales records to predict resale prices based on vehicle characteristics. The model considers manufacturer, model, year, mileage, fuel type, transmission, and engine size to provide accurate price estimates.

## Features

- **Machine Learning Model**: Random Forest Regressor with 92% R² accuracy
- **Web Interface**: Clean, professional Flask-based UI
- **Dynamic Filtering**: Manufacturer-specific model dropdown selection
- **Real-time Predictions**: Instant price estimates with detailed breakdowns
- **Responsive Design**: Modern, mobile-friendly interface

## Model Performance

- **R² Score**: 91.57% (92% rounded)
- **Mean Absolute Error**: $2,776.54
- **Training Data**: 50,000 records
- **Algorithm**: Random Forest (15 trees, max depth 5)

## Technology Stack

- **Backend**: Python 3.14, Flask 3.1.2
- **Machine Learning**: scikit-learn 1.8.0
- **Data Processing**: Pandas 2.3.3, NumPy 2.4.0
- **Model Persistence**: Pickle
- **Frontend**: HTML5, CSS3, JavaScript

## Project Structure

```
Car_price_prediction/
├── app.py                      # Flask web application
├── car_sales_data.csv          # Training dataset (50,000 records)
├── eda.ipynb                   # Exploratory Data Analysis & Model Training
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
├── .gitignore                  # Git ignore rules
├── models/
│   ├── model.pkl              # Trained Random Forest model
│   ├── label_encoders.pkl     # Categorical encoders
│   ├── feature_names.pkl      # Feature column names
│   └── info.pkl               # Model metadata (R², MAE)
└── templates/
    └── index.html             # Frontend UI
```

## Installation & Setup

### Prerequisites

- Python 3.10 or higher
- pip (Python package manager)
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Alishykhe/Car_price_prediction.git
cd Car_price_prediction
```

### Step 2: Create Virtual Environment

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
python app.py
```

The application will start at `http://127.0.0.1:5000`

## Usage

1. **Open your browser** and navigate to `http://127.0.0.1:5000`
2. **Select Manufacturer** from the dropdown (BMW, Ford, Porsche, Toyota, VW)
3. **Select Model** - automatically filters based on manufacturer
4. **Enter Vehicle Details**:
   - Year (e.g., 2020)
   - Mileage (e.g., 35000)
   - Fuel Type (Petrol/Diesel/Electric/Hybrid)
   - Transmission (Manual/Automatic)
   - Engine Size (e.g., 2.0)
5. **Click "Predict Price"** to get instant results

## Model Training

The model is trained using the following pipeline:

1. **Data Loading**: 50,000 car sales records from CSV
2. **Feature Engineering**:
   - Vehicle_Age = 2025 - Year
   - Mileage_Per_Year = Mileage / (Vehicle_Age + 1)
3. **Encoding**: Label encoding for categorical features
4. **Train-Test Split**: 80% training, 20% testing
5. **Algorithm**: Random Forest Regressor
   - n_estimators: 15
   - max_depth: 5
   - min_samples_split: 10
   - random_state: 42
6. **Evaluation**: R² score and Mean Absolute Error

To retrain the model, open `eda.ipynb` in Jupyter Notebook or VS Code and run all cells.

## API Endpoints

### GET `/`
Returns the main application page with prediction form.

### POST `/predict`
Accepts form data and returns predicted price.

**Form Parameters:**
- `manufacturer`: String (BMW, Ford, Porsche, Toyota, VW)
- `model`: String (model name)
- `year`: Integer (e.g., 2020)
- `mileage`: Integer (e.g., 35000)
- `fuel_type`: String (Petrol, Diesel, Electric, Hybrid)
- `transmission`: String (Manual, Automatic)
- `engine_size`: Float (e.g., 2.0)

## Dataset Information

- **Records**: 50,000 car sales
- **Manufacturers**: BMW, Ford, Porsche, Toyota, Volkswagen
- **Models**: 15 unique car models
- **Price Range**: $5,000 - $80,000
- **Years**: 2010 - 2024

## Key Features

- **Dynamic Model Filtering**: Model dropdown automatically updates based on selected manufacturer
- **Professional UI**: Modern gradient design with smooth animations
- **Input Validation**: Client-side and server-side validation
- **Error Handling**: Graceful error messages for invalid inputs
- **Responsive Layout**: Works on desktop, tablet, and mobile devices

## Troubleshooting

**Issue:** Module not found errors  
**Solution:** Ensure virtual environment is activated and dependencies installed

**Issue:** Model files not found  
**Solution:** Run all cells in `eda.ipynb` to generate model artifacts in `models/` folder

**Issue:** Flask app doesn't start  
**Solution:** Check that port 5000 is not in use, or change port in `app.py`

**Issue:** Predictions not showing  
**Solution:** Verify all 4 pickle files exist in `models/` directory

## Future Enhancements

- [ ] Add more manufacturers and models
- [ ] Implement price trend visualization
- [ ] Add comparison feature for multiple cars
- [ ] Deploy to cloud platform (AWS/Heroku)
- [ ] Add user authentication and saved predictions
- [ ] Integrate external APIs for real-time market data

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Author

**Ali Shykhe**
- GitHub: [@Alishykhe](https://github.com/Alishykhe)

## Acknowledgments

- Machine learning framework: scikit-learn
- Web framework: Flask
- Special thanks to the open-source community

---

**If you find this project helpful, please give it a star!**
