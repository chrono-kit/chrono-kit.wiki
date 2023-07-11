## chronokit.decomposition : Time series decomposition functions

#### decomposition.classical_decomposition
    func classical_decomposition(data, seasonal_period, method = 'add', show = True)

Classical Decomposition for univariate time series data.

Chapter 6.3 of the textbook is taken as a reference: 

'Hyndman, Rob J., and George Athanasopoulos. Forecasting: principles
and practice. OTexts, 2014.'.

    Arguments:

    *data (array_like): Time series data to perform decomposition on
    *seasonal_period (int): Seasonal period of the given data
    *method (Optional[str]): Decomposition method to be used; "add" or "mul"
    *show (Optional[bool]): Whether to plot the decomposition results
    
    Returns:

    *trend (array_like): Trend component of the decomposition
    *seasonal (array_like): Seasonal component of the decomposition
    *remainder (array_like): Remainders of the decomposition

## chronokit.exponential_smoothing : Exponential Smoothing models for univariate time series data

All of the smoothing methods have been written as the below textbook as a reference:

'Hyndman, Rob J., and George Athanasopoulos. Forecasting: principles
and practice. OTexts, 2014.'

### exponential_smoothing.ExponentialSmoothing: 
    class ExponentialSmoothing(dep_var, trend=None, damped=False, seasonal=None, seasonal_periods=None, 
    initialization_method="heuristic", **kwargs)

Exponential Smoothing model for time series data

    Parameters:
    
    *dep_var (array_like): Univariate time series data
    *trend (Optional[str]): Trend component; None or "add"
    *damped (bool): Damp factor of the trend component; False if trend is None
    *seasonal (Optional[str]): Seasonal component; None, "add" or "mul"
    *seasonal_periods (Optional[int]): Cyclic period of the seasonal component; int or None if seasonal is None
    *initialization_method (str): Initialization method to use for the model parameters; "heuristic" or "mle"

    Keyword Arguments:

    ** alpha (float): Smoothing parameter for level component; takes values in (0,1)
    ** beta (float): Smoothing parameter for trend component; takes values in (0,1)
    ** phi (float): Damp factor for trend component; takes values in (0,1]
    ** gamma (float): Smoothing parameter for seasonal component; takes values in (0,1)
    
#### Methods
* fit(): fit to the given data
    
* [predict(h)](#predict(h)): predict the next h values
    
##### predict(h)
    
    Arguments:
    
    *h (int): The future timesteps to predict.

    Returns:

    *forecast (array_like): Forecasted next h values.

### exponential_smoothing.ETS: 
    class ETS(dep_var, error_type="add", trend=None, damped=False, seasonal=None, seasonal_periods=None, 
    initialization_method="heuristic", **kwargs)

ETS (Error, Trend, Seasonality) model for time series data.

    Parameters:
    
    *dep_var (array_like): Univariate time series data
    *error_type (str): Type of error of the ETS model; "add" or "mul"
    *trend (Optional[str]): Trend component; None or "add"
    *damped (bool): Damp factor of the trend component; False if trend is None
    *seasonal (Optional[str]): Seasonal component; None, "add" or "mul"
    *seasonal_periods (Optional[int]): Cyclic period of the seasonal component; int or None if seasonal is None
    *initialization_method (str): Initialization method to use for the model parameters; "heuristic" or "mle"

    Keyword Arguments:

    ** alpha (float): Smoothing parameter for level component; takes values in (0,1)
    ** beta (float): Smoothing parameter for trend component; takes values in (0,1)
    ** phi (float): Damp factor for trend component; takes values in (0,1]
    ** gamma (float): Smoothing parameter for seasonal component; takes values in (0,1)
    
#### Methods
* fit(): fit to the given data
    
* [predict(h,confidence=None)](#predict(h,confidence=None)): predict the next h values
    
##### predict(h,confidence=None)
    
    Arguments:
    
    *h (int): The future timesteps to predict.
    *confidence (Optional[float]): Confidence level to generate prediction intervals; None or values between 
    (0,1)

    Returns:

    *forecast (array_like): Forecasted next h values. Also returns upper and lower confidence bounds if 
     confidence argument is not None.

## chronokit.preprocessing : Preprocessing methods for time series data

* [BoxCox](#preprocessing.BoxCox)

* [StandardScaling](#preprocessing.StandardScaling)

* [MinMaxScaling](#preprocessing.MinMaxScaling)

### preprocessing.BoxCox: 
    class BoxCox()

Box-Cox transformation for time series data.

    Attributes:
    
    *lambdas (dict): Lambda values used for the previously transformed data
    *transformed_axis (int): The axis the transformation was made on. One of [-2,-1,0,1].
    
#### Methods

* [transform(data,axis=-1,lambda_values={})](#transform(data,axis=-1,lambda_values={})): transform the given data
    
* [inverse_transform(data,names=[])](#inverse_transform(data,names=[])): inverse transform the given data
    
##### transform(data,axis=-1,lambda_values={})
 
    Arguments:

    *data (array_like): Time series data to transform
    *axis (int): Axis to perform the transformation on
    *lambda_values (Optional[dict]): Lambda values for the transformation; will be estimated if given as an 
     empty dict.
    
    Returns:
    
    *transformed (array_like): Transformed data 
        
##### inverse_transform(data,names=[])
        
    Arguments:

    *data (array_like): Time series data to transform
    *names (Optional[list]): Keys for data to inverse transform if partial transformation is desired
    
    Returns:
    
    *transformed (array_like): Inverse transformed data

### preprocessing.StandardScaling: 
    class StandardScaling()

Standard scaling for time series data.

    Attributes:
    
    *locations (dict): Location values used for the previously transformed data
    *scales (dict): Scale values used for the previously transformed data
    *transformed_axis (int): The axis the transformation was made on. One of [-2,-1,0,1].
    
#### Methods

* [transform(data,axis=-1,locations={},scales={})](#transform(data,axis=-1,locations={},scales={})): transform the given data
    
* [inverse_transform(data,names=[])](#inverse_transform(data,names=[])): inverse transform the given data
    
##### transform(data,axis=-1,locations={},scales={})
 
    Arguments:

    *data (array_like): Time series data to transform
    *axis (int): Axis to perform the transformation on
    *locations (Optional[dict]): Location values to be used for scaling the data; will be taken as the mean if 
     not given
    *scales (Optional[dict]): Scale values to be used for scaling the data; will be taken as the std if not 
     given

    Returns:
    
    *transformed (array_like): Transformed data 
        
##### inverse_transform(data,names=[])
        
    Arguments:

    *data (array_like): Time series data to transform
    *names (Optional[list]): Keys for data to inverse transform if partial transformation is desired
    
    Returns:
    
    *transformed (array_like): Inverse transformed data

### preprocessing.MinMaxScaling: 
    class MinMaxScaling(feature_range=(0,1))

Min-max scaling for time series data.
    
    Parameters:
    
    *feature_range (Optional[iterable]): Value bounds for the data to be scaled on
 
    Attributes:
    
    *mins (dict): Min. values used for the previously transformed data
    *maxes (dict): Max. values used for the previously transformed data
    *lb (float): Lower bound value for the transformed data
    *ub (float): Upper bound value for the transformed data
    *transformed_axis (int): The axis the transformation was made on. One of [-2,-1,0,1].
    
#### Methods

* [transform(data,axis=-1)](#transform(data,axis=-1)): transform the given data
    
* [inverse_transform(data,names=[])](#inverse_transform(data,names=[])): inverse transform the given data
    
##### transform(data,axis=-1)
 
    Arguments:

    *data (array_like): Time series data to transform
    *axis (int): Axis to perform the transformation on

    Returns:
    
    *transformed (array_like): Transformed data 
        
##### inverse_transform(data,names=[])
        
    Arguments:

    *data (array_like): Time series data to transform
    *names (Optional[list]): Keys for data to inverse transform if partial transformation is desired
    
    Returns:
    
    *transformed (array_like): Inverse transformed data

## chronokit.utils : Utility functions related to time series analysis and forecasting

### utils.vis_utils: Visual utility functions, mainly for plotting

#### vis_utils.plot_decomp(trend, seasonal, remainder, figsize=(12,8), colors=None, style=None)

    func plot_decomp(trend, seasonal, remainder, figsize=(12,8), colors=None, style=None)

Utility function for plotting time series decomposition results

    Arguments:

    *trend (array_like): Trend component of the decomposition
    *seasonal (array_like): Seasonal component of the decomposition
    *remainder (array_like): Remainders of the decomposition
    *figsize (Optional[tuple]): Size of the plot
    *colors (Optional[iterable]): Colors of the lines/points on the plot
    *style (Optional[str]): Style of the plot 
     'https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html'

#### vis_utils.plot_train_test_split(train_data, test_data, val_data=None, figsize=(12,8), title: str =None, colors=None, style=None)

    func plot_train_test_split(train_data, test_data, val_data=None, figsize=(12,8), title: str =None, 
    colors=None, style=None)

Utility function for plotting train test split

    Arguments:

    *train_data (array_like): Training data of the split
    *test_data (array_like): Test data of the split
    *val_data (Optional[array_like]): Val data of the split if data is splitted as train/val/test
    *figsize (Optional[tuple]): Size of the plot
    *title (Optional[str]): Title of the plot
    *colors (Optional[iterable]): Colors of the lines/points on the plot
    *style (Optional[str]): Style of the plot 
    'https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html'

#### vis_utils.plot_predictions(y_true, y_pred, bounds=None, pre_vals=None, figsize=(12,8), colors=None, bounds_fill_alpha=0.7, title=None, style=None, metrics=None)

    func plot_predictions(y_true, y_pred, bounds=None, pre_vals=None, figsize=(12,8), colors=None, 
    bounds_fill_alpha=0.7, title=None, style=None, metrics=None)

Utility function for plotting prediction results of the time series model

    Arguments:

    *y_true (array_like): Ground truth values
    *y_pred (array_like): Predicted values
    *bounds (Optional[iterable]): Confidence bounds for the prediction interval
    *pre_vals (Optional[array_like]): Values that come before the predicted values i.e; last n-points of the 
    training data
    *figsize (Optional[tuple]): Size of the plot
    *colors (Optional[iterable]): Colors of the lines/points on the plot
    *bounds_fill_alpha (Optional[float]): Alpha for the transparency of the filled values between confidence 
    bounds
    *title (Optional[str]): Title of the plot
    *style (Optional[str]): Style of the plot 
    'https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html'
    *metrics (Optional[iterable]): Evaluation metrics to use for the predictions to report on the plot

### utils.evaluation_utils: Utility functions for model evaluation

#### evaluation_utils.mae(y_pred, y_true)

    func mae(y_pred, y_true)

 Mean Absolute Error

    Arguments:

    *y_pred (array_like): Predicted values
    *y_true (array_like): Ground truth values

    Returns:

    *mae (float): Mean absolute error

#### evaluation_utils.mse(y_pred, y_true)

    func mse(y_pred, y_true)

 Mean Squared Error

    Arguments:

    *y_pred (array_like): Predicted values
    *y_true (array_like): Ground truth values

    Returns:

    *mse (float): Mean squared error

#### evaluation_utils.rmse(y_pred, y_true)

    func rmse(y_pred, y_true)

 Root Mean Squared Error

    Arguments:

    *y_pred (array_like): Predicted values
    *y_true (array_like): Ground truth values

    Returns:

    *rmse (float): Root mean squared error
