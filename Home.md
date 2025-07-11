
## Model checkpoints

[Model checkpoints](https://drive.google.com/drive/folders/1FtGjLJc_JNwLs0cey3euyzUxwpids10G?usp=drive_link)

## Datasets trained on

[Datasets](https://drive.google.com/drive/folders/10qLVcGkJlLplKjIluRc9GEyQhcqpyhhD?usp=drive_link)

| Source					| Image count | Class count | Imago class | Early stage class | Species type   | Region   | Comments
|---------------------------|-------------|-------------|-------------|-------------------|----------------|----------|------------------------------------
| mothsofindia.org   		| 44k         | 3364        | 3060        | 304               | moth           | india    | Contains 411 spp. classes
| ifoundbutterflies.org   	| 66k         | 1554        | 1125        | 429               | butterfly      | india    | Contains 35 spp. classes
| indianodonata.org			| 13k         | 737         | 510         | 200               | odonata        | india    | Contains 27 spp. classes <br/>& 157 empty classes
| indiancicada.org		   	| 1k          | 308         | 308         | 7                 | cicada         | india    | Contains 1 spp. classes <br/>& 139 empty classes
| inaturalist.org           | 232k        | 4221        | 3773        | 448               | all            | india    | Contains <br/>2732 moth, <br/>976 butterfly, <br/>370 odonata, <br/>154 cicada classes
| indiabiodiversity.org   	| 12k         | 1444        | 1444        | 0                 | moth+butterfly | india    | Contains typo in class names, <br/>uses legacy class names
| insecta.pro               | 25k         | 5068        | 5068        | 0                 | moth+butterfly | all      | Low res images (320x~250)
| wikipedia.org				| 2k          | 1825        | 1825        | 0                 | moth+butterfly | india    | Low res images (220x~160)




## Using mynnlib & the models

#### Prerequisites:
```
python -m pip install --upgrade pip setuptools wheel
pip install pandas seaborn
pip install scikit-learn
pip install pillow
pip install tensorflow
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

`torch.cuda.is_available()` must return `True`

```
pip install matplotlib
pip install opencv-python
pip install python-Levenshtein
pip install imagehash
```

Note: Refer `prerequisites.ipynb` for more details

#### Import library:
```
import mynnlib
from mynnlib import *
```

#### Run prediction on an image:
```
model_data = torch.load("path-to-model-checkpoint.pth", weights_only=False)
prediction = predict("path-to-image.jpg", model_data)
```

#### Run top 5 prediction on an image:
```
model_data = torch.load("path-to-model-checkpoint.pth", weights_only=False)
prediction = predict_top_k("path-to-image.jpg", model_data, 5)
```

#### Train a new model:
```
model_data = init_model_for_training("path-to-train-data-dir", "path-to-val-data-dir", batch_size=32, arch="resnet152", image_size=224, robustness=0.2, lr=1e-4, weight_decay=1e-4, silent=False)
num_epochs = 5
train(model_data, num_epochs, "path-to-output-model-checkpoint-ep###.pth", -0.01)
```

#### Retrain an existing model:
```
model_data = torch.load("path-to-model-checkpoint.pth", weights_only=False)
model_data = prepare_for_retraining(model_data, "path-to-train-data-dir", "path-to-val-data-dir", batch_size=32, image_size=224, robustness=0.2, silent=False)
num_epochs = 5
train(model_data, num_epochs, "path-to-output-model-checkpoint-ep###.pth", -0.01)
```