# Student At-Risk Predictor

A small app that estimates which students may fail and shows the reasons.

## The problem

Teachers often notice a struggling student too late. This tool gives an early warning with reasons.

## Features

- Single student prediction with risk percentage and level
- Reasons in simple English and a factor chart
- Suggestions based on the student's weak points
- Whole class check from a CSV file, with download
- Model performance section
- Three example students

## Dataset

This project uses **generated demo data** (600 rows), not real school records. The script
`make_data.py` creates it using patterns I chose plus random noise. So the scores below show
how well the models learn those patterns. They do not show how well this would work in a real school.

## Results

Tested on 150 students that were not used for training.

| Model | Accuracy | Precision | Recall | F1-score | Training CV F1 |
|---|---|---|---|---|---|
| Logistic Regression | 70.7% | 56.7% | 71.7% | 63.3% | 69.4% |
| Random Forest | 73.3% | 60.7% | 69.8% | 64.9% | 64.1% |

The app uses Logistic Regression. It was chosen by cross-validation on the training data, so the
test data stayed separate for the final check. These numbers are from scikit-learn 1.9.1 and may
change slightly if you retrain with another version.

## How to run

Needs Python 3.10 or newer. Installing the packages needs internet once. After that the app
works offline and needs no API key.

    pip install -r requirements.txt
    streamlit run app.py

To retrain and see the results:

    python train.py

If you retrain, update the table above.

## How the explanation works

Each value is swapped with a typical value, one at a time, to see how much the model score changes.
It describes what the model uses. It does not prove what causes a student to struggle.

## Note

The model is a helping tool for teachers, not a final decision about any student.

## Project structure

    app.py                  Streamlit page
    train.py                trains and compares the models
    model_utils.py          prediction, reasons, suggestions, file checks
    make_data.py            creates the demo data
    data/students.csv       training data
    data/sample_class.csv   30 students to try the class view
    model.pkl               saved model
    results.json            test results
    requirements.txt
    .streamlit/config.toml  colors

## Screenshot

Add your own screenshot here.

## Author

Amir Abbas, GitHub: github.com/amir6862
