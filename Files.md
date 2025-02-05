# Python Files

## Main Files

### `ObjectDetectorTest.py`
A program to test Object detection AI models using a Tkinter UI

### `TestRunner.py`
UI program that uses Tkinter and allows users to test the AI models with the images they desire and shows the outputs


## Secondary / Training Files

### `ObjectDetectorTrain.py`
Training program designed to learn to identify all elements from TTT drawings located in `TrainingData/Drawings`

### `NumFinderFonts.py`
Training program designed to learn to identify numbers from 0-9 from `TrainingData/Numbers/Fonts`

### `CSV_Formatter.py`
A program that allows you to change the format of .csv files created from training to a more manageable format for google sheets

### `ChatExample.py`
An example code from ChatGPT that was used to have an example on how to use tensorflow

### `UI_code.py`
A file that was used to create a model UI using Tkinter and CustomTkinter before implementing the UI to `TestRunner.py`



# Folders

### Models
A folder where AI models are stored so they can be used later for predictions

### runs/detect
A folder where the training data from the object detction models is stored

### TrainingData
A folder that contains all the images that have been used for the creation and training of this AI
The folder is structured as follows:
* **Drawings**                            _Entire Technical Drawings for final testing and training_
* **NumbsDataset.v6i.yolov8**             _Version 6 of the dataset, featuring 20 annotated images_
* **NumbsDataset.v5i.yolov8**             _Version 5 of the dataset, featuring 12 annotated images_
* **Numbers**                             _Datasets of numbers for simple testing_
    * **Basics**                          _Numbers 0-9 - DIFFERENT: || SAME: font, size, position_
    * **Fonts**                           _Numbers 0-9 - DIFFERENT: font || SAME: size, position_