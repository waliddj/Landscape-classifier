# Landscape-classifier
This project combines three models with different architectures to perform binary classification of landscape images; if the classification is positive, the selected image is moved to another folder.

# Why this project?
It all started with my friend Emeric, who wanted to share with his friend the landscape pictures he took during his exchange year in China. Yet Emeric encountered a major problem; During his journey he took about 12 thousand pictures (pictures with friends, cars, animals... etc). So, Classifying landscape images manually would take him more than two weeks (let's admit it, it is very boring). Therefore, I kindly offered my help by designing this project.

# Dataset
The dataset used to train the models was divided into three main folders: *Train*, *Test*, *Validation* datatset. Each split into two subfolders: ```0``` and ```1```, Where ```1``` represents landscape images dataset, and ```0``` images of:
- Cars.
- Flowers.
- Groupe of friends.
- Aircrafts.
- Human faces.
- Cats and dogs.

## Datasets source:
- [Landscape images dataset]()
- [Friendship images datasets]()
- [Cars images dataset]()
- [Flowers images dataset]()
- [Aircraft images dataset]()
- [Human faces images dataset]()
- [Cats and dogs images dataset]()

# Project Architecture
As mentiened in the description, this project combines three models
## Model 1: The first model uses transfer learning with EfficientNetV2B0 as the backbone and applies feature extraction, then fine tuned.

## Model 2: The second model uses transfer learning with EfficientNetV2B0 as the backbone and applies feature extraction.

## Model 3: CNN-based model with a data augmentation layer that performs a random flip (```horizontal_and_vertical```), a random rotation of 0.5 and a normalization layer.

