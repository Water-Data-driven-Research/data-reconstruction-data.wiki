![implementation diagram](imgs/adatbetoltes.drawio.png)

# Overview

The `DataLoader` (Abstract) class is the base of the whole data loading system. Since it's an abstract class, it cannot be instantiated; it can only be inherited: every algorithm has its own data loader class derived from `DataLoader`. Each one of these is designed to serve the given algorithm with the required information using the `load_data` method.

The `load_data` methods are different due to the various data dependencies of each algorithm. Every derived `DataLoader` class stores the loaded time series in the same data structure to ensure consistency.

These `DataLoader` classes are responsible for keeping the date formats consistent and rounding the numbers to integers. Every other algorithm-specific data transformation will happen in the `DataPreprocessor` classes.

For the sake of system integrity, the derived `DataLoader` classes each instantiate a `dataclass` with the loaded data. The `dataclass` is stored as an instance variable, and then later it can be converted into a dictionary. This way, we don't pass the raw data as arguments; we just pass these dictionaries to the `PreProcessor` instances or the algorithms. 

In the case of the training modules, the target processed time series will be loaded with the static `load_f_data` method in the `DataLoader` class.

# Description of classes

## The base data loader
The base data loader class has the following functions:

- **constructor:**
  - `self.data`
  - `self.t_delta `
  - `self.d_nature_dict` (test or train)
  - `self.fill_methods` (it contains the fill methods in a dict with the data types as the keys)
- **member function:**
    - `load_data` (abstract)
    - `load_data_basic` (This is the basic load_data method. It's used in ML, TA, Crawl)
    - `load_p_data` (loads the target processed data)
    - `load_file` (loads the file and reads its specs for data loading)
- **static methods:**
    - `r_p_fill` (fills the registered and processed data)
    - `de_fill` (fills the detected data properly)
    - `di_fill` (fills the discharge data properly)
    - `save_output_data` (saves the output data into the original .json format, as we got it)

## Rule-based algorithms

- `RuleMLDataLoader`: This class is inherited by both loaders, and it doesn't load anything; it just serves as a base for the other two data loaders.
- `CrawlDataLoader`: Loads data for the crawl algorithm. Loads the following:
  - Neighboring stations' detected time series
- `SawtoothDataLoader`: Loads data for the saw tooth algorithm. Loads the following:
  - Neighboring stations' registered time series

## Deep Learning algorithm

- `DLModelDataLoader`: Loads data for the Deep Learning algorithm (inference only). Loads the following:
  - Target station's registered time series
  - Neighboring stations' processed time series

- `DLEvaluatorDataLoader`: Loads data for the evaluation of a Deep Learning model. Loads the following:
  - Target station's registered and processed time series
  - Result of the Deep Learning algorithm

## Evaluation

- `ResultDataLoader`: Loads results of algorithms for unsupervised evaluation
- `UnsupervisedEvalDataLoader`: Loads data for unsupervised evaluation. Loads the following:
  - Results of algorithms (using `ResultDataLoader`)
  - Target station's registered time series 
  - Neighboring stations' processed time series
- `SupervisedEvalDataLoader`: Loads data for supervised evaluation. Loads the following:
  - Target station's registered and processed time series
  - Neighboring stations' processed time series
- `DischargeDataLoader`: Loads necessary data for the discharge calculation. Loads the following:
  - Target station's processed time series
  - Neighboring stations' processed time series
  - Null points and river kilometers for the target and neighboring stations
  - All water discharge time series
  - KH curve data *(a measured (fixed) dependence between the water level and the K number)*

## Other

- `UltimateDataLoader`: Loads all raw data.