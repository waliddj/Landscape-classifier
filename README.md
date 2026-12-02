# Landscape-classifier
This project combines three models with different architectures to perform binary classification of landscape images; if the classification is positive, the selected image is moved to an output folder.

# Why this project?
It all started with my friend Emeric, who wanted to share with his friend the landscape pictures he took during his exchange year in China. Yet Emeric encountered a major problem; During his journey he took about 12 thousand pictures (pictures with friends, cars, animals... etc). So, Classifying landscape images manually would take him more than two weeks (let's admit it, it is very boring). Therefore, I kindly offered my help by designing this project.

# Dataset
```
\Dataset
  |_Train
    |_0
    |_1
  |_Test
    |_0
    |_1
  |_Validation
    |_0
    |_1
```    
The dataset used to train the models was divided into three main folders: *Train*, *Test*, *Validation* datatset. Each split into two subfolders: ```0``` and ```1```, Where ```1``` represents landscape images dataset, and ```0``` images of:
- Cars.
- Cats.
- Groupe of friends.
- Aircrafts.
- People.
- Dogs.
- Flowers.
- Fruits.
- Motorbikes.

## Datasets source:
- [Landscape images dataset](https://www.kaggle.com/datasets/arnaud58/landscape-pictures)
- [Friendship images datasets](https://www.kaggle.com/datasets/akash14/friendship-datasettoddlerteenadults-image-csv)
- [Natural Dataset](https://www.kaggle.com/datasets/prasunroy/natural-images)


# Project Overflow
## Model Architecture
As mentioned in the description, this project combines three models
- Model 1: The first model uses transfer learning with EfficientNetV2B0 as the backbone and applies feature extraction, and is then fine-tuned.

- Model 2: The second model uses transfer learning with EfficientNetV2B0 as the backbone and applies feature extraction.

- Model 3: CNN-based model with a data augmentation layer that applies a random flip (`horizontal_and_vertical`), a random rotation factor of `0.5` and a normalization layer.

## Pipeline
The **first model** scans the images from the input folder and performs binary classification on them as follows:
- If the classification is positive *(i.e., the image is a landscape picture)*, the image is moved to an output folder.

- If the classification is negative, the image stays in the input folder.

After that, the **second model** scans the output folder to verify that the classification was performed correctly. Moreover, if the model classifies an image as not being a landscape picture, it moves that image back to the input folder.

Finally, the **third model** scans the output folder to confirm that only landscape pictures remain. If it finds a non-landscape image, it moves that image back to the input folder.

Summary:
The second and third models both take the output folder of the first model as their input. The second model verifies the classification and moves any rejected images (those it classifies as not being landscape pictures) back to the first model’s input folder. Likewise, the third model scans the output folder to confirm that only landscape pictures remain; if it finds a non-landscape image, it also moves that image back to the input folder. Therefore, the output of both the second and third models becomes input to the first model.

# Appendix
The choice of pipeline for this project was mainly motivated by my desire to challenge myself to build a binary classification model using different architectures and to combine them in a single project.
