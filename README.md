# Applied Machine Learning Course Projects

I built these notebooks in early 2022 while following an online machine learning
course. Each notebook applies a different model to a small prediction problem.
They are grouped here because they were guided course projects rather than four
independent applications.

## Projects

- `car-sales-ann` trains a small neural network to predict a car purchase amount.
- `chicago-crime-forecasting` aggregates historical crime records and forecasts
  future counts with Facebook Prophet.
- `avocado-price-forecasting` explores avocado prices and forecasts future values
  with Prophet.
- `traffic-sign-classification` builds a LeNet-style convolutional neural network
  for traffic sign images.

Together, these projects introduced me to feature scaling, neural networks,
convolution, time-series forecasting, confusion matrices, and model evaluation.

## Running the notebooks

Create a virtual environment, install the libraries you need, then launch
Jupyter:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

The car-sales and avocado datasets are included. The Chicago crime CSV files and
traffic-sign pickle files are not included, so those notebooks will not run from
start to finish without obtaining the original course datasets.

These notebooks use 2022-era APIs. In particular, the original `fbprophet`
package is now named `prophet`; current environments may require changing the
import to `from prophet import Prophet`. TensorFlow and Keras code may also need
version-related updates.

## Status

Archived course work. There is no deployed application or live demo.
