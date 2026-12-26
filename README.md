# Calendar-Aware Order Value Prediction

This project uses date and time details to predict order value. It checks whether month, weekday, quarter, hour, or weekend information helps the model. The data is made up for practice.

## What this project does

- Reads the order date and time.
- Creates useful calendar details.
- Trains a model to predict `OrderValue`.
- Checks the model on data it did not train on.

## Project files

- `Calendar_Aware_Order_Value_Prediction.ipynb` — steps, code, and results.
- `retail_customer_orders_practice.csv` — the practice data.
- `results.png` — model scores from the test data.
- `workflow_diagram.png` — a simple view of the project steps.

## Run it

1. Install Python.
2. Run `pip install -r requirements.txt`.
3. Open the notebook in Jupyter.
4. Run each cell from top to bottom. Keep the CSV beside the notebook.

## Test results

| MAE | RMSE | R-squared |
| ---: | ---: | ---: |
| 985.58 | 1,635.70 | 0.925 |

Lower MAE and RMSE are better. R-squared closer to 1 is better. These scores are examples from this practice data, not a promise of results on other data.

![Test results](results.png)

![Project workflow](workflow_diagram.png)
