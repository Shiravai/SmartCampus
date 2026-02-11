# Smart Campus – Classroom Occupancy Detection

This project presents a machine learning pipeline for predicting classroom occupancy
based on environmental sensor data, as part of the Smart Campus course project.

The notebook includes data loading, exploratory data analysis (EDA), preprocessing,
model training, evaluation, and performance analysis.

## Authors
- Shira Vainer (206533184)
- Menalu Chekol (328858071)
- Trngo Abawa (332565050)
- Zohar Shalom (212512032)

## Project Files

The project directory must contain the following files in the same folder:

- SmartCampus.ipynb  
- Occupancy.csv  
- README.md  

The notebook assumes that the dataset file (Occupancy.csv) is located in the same directory.
If the file is missing or placed in a different directory, the notebook will not run.

## Dataset Description

The dataset contains environmental sensor measurements collected from a classroom environment.

Features include:
- Temperature
- Humidity
- Light
- CO₂
- Humidity Ratio

The target variable is:
- Occupancy  
  - 0 indicates the classroom is not occupied  
  - 1 indicates the classroom is occupied  

The dataset is imbalanced, with the classroom being unoccupied most of the time.
Therefore, evaluation metrics beyond accuracy are used.

## Running the Notebook

1. Open the file `SmartCampus.ipynb` using Jupyter Notebook or Visual Studio Code.
2. Make sure a Python kernel is selected and active.
3. Run the notebook from top to bottom using the "Run All" option.

The notebook is fully self-contained and does not require any manual input during execution.

## Environment Requirements

The notebook was developed using Python 3 and relies on standard data science libraries,
including:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

If required, missing packages can be installed using:
