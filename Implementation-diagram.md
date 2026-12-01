![implementation diagram](imgs/adatbetoltes.drawio.png)

# Overview

Multiple classes are responsible for preparing data for the data loaders. We:
- Download the JSON files
- Load the JSON files into memory (making some basic transformations)
- Preprocess them (e.g. filling in missing data in the time series)
- Save them as a CSV afterward

For the sake of system integrity, the `DataLoader` classes (apart from `DataLoaderJson`) each instantiate a `dataclass` with the loaded data. The `dataclass` is stored as an instance variable, and then later it can be converted into a dictionary. This way, we don't pass the raw data as arguments; we just pass these dictionaries to the `PreProcessor` instances or the algorithms.

# Description of classes

## Preparing data for the rest of the data loaders
There are steps each time series data has to go through before reaching any algorithm specific data loader, using the following classes:
- `DataDownloader`: Downloads JSON data from a given Google Drive directory. Saves the downloaded data in `data/json/`.
- `DataLoaderJson`: Loads a specific time series and makes basic transformations. The resulting time series will be saved as a class variable (`pd.Series`). The transformations are:
  - Making the key of the time series a `pd.TimeStamp`
  - Making empty rows for missing values. Each time series has a `time_delta` which is the time between the measurements. The raw time series may have missing measurements.
  - Changing unit of measurement from metres to centimetres
- `DataPreprocessorJson`: This is the class used for filling the missing data. Has 3 different functions depending on what kind of time series is loaded. The 3 groups are:
  - registered or processed data
  - observed data
  - discharge data
- `DataSaver`: Saves the preprocessed data as CSV in `data/csv`.

More can be read about the structure and format of the saved files [here](https://github.com/Water-Data-driven-Research/data-reconstruction-data/wiki/Saved-and-loaded-data-structure).

## Rule-based algorithms

- `RuleMLDataLoader`: This class is inherited by both loaders, and it doesn't load anything; it just serves as a base for the other two data loaders.
- `CrawlDataLoader`: Loads data for the crawl algorithm. Loads the following:
  - Neighboring stations' detected time series
- `SawtoothDataLoader`: Loads data for the sawtooth algorithm. Loads the following:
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