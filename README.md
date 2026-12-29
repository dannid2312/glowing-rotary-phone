# Student dropout prediction

A web app that predicts whether a university student is likely to graduate or drop out, so that staff can offer help early.
Enter one student by hand, or upload a CSV file to check many at once.

- **Live app:** [Streamlit](https://glowing-rotary-phone-fxfwve4d6yro9hnwa8rfpq.streamlit.app/)
- **Data dashboard:** [Tableau](https://public.tableau.com/views/ProjectEDU/Dashboard1)
- **Full report:** [docs/student-dropout.md](docs/student-dropout.md) (in Indonesian)

## Results

Three models were tuned with 5-fold cross-validation and tested on 726 students the models had not seen.

| Model | Accuracy | Dropouts found (recall) | Precision for dropouts |
|---|---|---|---|
| Decision tree | 83% | 81% | 77% |
| Random forest | 89% | 84% | 87% |
| **Gradient boosting** (used in the app) | 89% | **88%** | 83% |

Gradient boosting was chosen because it misses the fewest students who drop out. Grades and courses passed in the first two
semesters matter most, followed by whether tuition fees are up to date and age at enrolment.

## Run it

Use Python 3.10 to 3.13.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run dashboard.py
```

## Files

| File | What it is |
|---|---|
| `dashboard.py` | The Streamlit app |
| `program.py` | Prepares the data and makes the prediction |
| `columns_dict.py` | Column names and category labels |
| `model/` | Trained models, scalers and PCA transforms |
| `docs/` | Project reports |

## Also here: employee attrition

[docs/employee-attrition.md](docs/employee-attrition.md) (in Indonesian) looks at why employees leave a company. Its logistic
regression model finds 78% of the employees who leave. Low job level, sales representative and laboratory technician roles,
and overtime are linked most strongly to leaving.

## Data

Both datasets come from the [Dicoding dataset collection](https://github.com/dicodingacademy/dicoding_dataset). The companies
in the reports are fictional.
