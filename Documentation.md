## chronokit.decomposition : Time series decomposition functions


### decomposition.classical_decomposition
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
    *reaminder (array_like): Remainders of the decomposition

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
* fit() fit to the given data
    
* [predict(h)](#predict(h)) predict the next h values
    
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
* fit() fit to the given data
    
* [predict(h,confidence=None)](#predict(h,confidence=None)) predict the next h values
    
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

* [standard scaling](#StandardScaling)

* [min-max scaling](#MinMaxScaling)

### preprocessing.BoxCox: 
    class BoxCox()

Box-Cox transformation for time series data.

    Attributes:
    
    *lambdas (dict): Lambda values used for the previously transformed data
    *transformed_axis (int): The axis the transformation was made on. One of [-2,-1,0,1].
    
#### Methods

* [transform(data,axis=-1,lambda_values={})](#transform(data,axis=-1,lambda_values={}):) transform the given data
    
* inverse_transform(self, data, names: list = []) inverse transform the given data
    
##### transform(data,axis=-1,lambda_values={}):
        
Transform given data with box-cox method

    Arguments:

    *data (array_like): Time series data to transform
    *axis (int): Axis to perform the transformation on
    *lambda_values (Optional[dict]): Lambda values for the transformation; will be estimated if given as an 
     empty dict.
    
    Returns:
    
    *transformed (array_like): Transformed data 
        
##### inverse_transform(self, data, names = []):
        
Inverse transform given data

    Arguments:

    *data (array_like): Time series data to transform
    *names (Optional[list]): Keys for data to inverse transform if partial transformation is desired
    
    Returns:
    
    *transformed (array_like): Inverse transformed data    