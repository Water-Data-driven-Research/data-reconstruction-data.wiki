This page contains information about the structure of existing and newly created folders, as well as saved data.

# Project file structure
The project is inside the `dr_data` folder. In it there are 4 more folders:
- `base`
  - Contains the `BaseInterface` class, which is what the rest of the interface classes will be derived from.
- `data`
  - In the `raw` folder, and also directly in this folder are the scripts that:
    - download, then load raw JSON files;
    - transform and save them into usable CSV files;
    - dump calculated parameters and other useful data into a JSON file.
  - Contains the script that handles loading in data for the different processes:
    - `dl`: loads data for Deep Learning algorithms;
    - `basic_algos`: loads data for rule-based algorithms like sawtooth or crawl;
    - `eval`: loads data for processed data evaluation.
- `interfaces`
  - Contains the dataclasses for the data loading algorithms. The structure is the same as the `data` folder discussed above, minus the `raw` folder which is not present.
- `tests`
  - Contains unit tests for the different modules and processes.

- The folder also includes the `DataDownloader` class.

# Saving data
Every file that's generated from the downloaded data, (like JSON or CSV) tables are saved in `data` (so after using it there will be two folders in the root directory: `dr_data` and `data`). There are will be multiple folders depending on what kind of data is saved:
- `DataDownloader`: Saves the raw downloaded JSON files into `data/json`;
- `JsonDumper`: Saves transformed/calculated data into `data/generated`;
- `DataSaver`: Saves CSV tables into `data/csv`;
The default saving path can always be changed by passing a `Path` object in the `folder_path` parameter when instantiating the class.