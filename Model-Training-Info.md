# CSU-Vert training docs

## Config
Several Python dataclasses are used to make the training parameters easy to configure and modify.

### Model Config 
This configuration class contains the high-level options for a new training run. Changing these parameters can have a significant impact on model performance, so they should be modified carefully and with appropriate experimentation. ModelConfig contains the following parameters:
- `architecture`: Selects the segmentation architecture. Options include "Unet" and "Deeplabv3plus". UNet is generally lighter weight and often performs well on smaller datasets. DeepLabV3+ is more computationally expensive but can achieve better performance in some cases, particularly with larger datasets. The current models use a UNet architecture, but as the dataset grows DeepLabV3+ may yield better results.
- `encoder_name`: Specifies the backbone encoder used by the model (for example "resnet34", "resnet50", etc.). See the following link for a list of available encoders: [Smp Encoder Information](https://smp.readthedocs.io/en/latest/encoders.html).
- `encoder_weights`: Optional parameter specifying pretrained weights used to initialize the encoder. Leave this empty to train the model from scratch. If pretrained weights are used, ensure the input images are normalized appropriately (e.g., ImageNet normalization when using ImageNet weights).
- `in_channels`: Number of input image channels. In most cases this should be set to 3 for RGB imagery.
- `num_classes`: Number of output segmentation classes. The current classes are:
("BG", "Forb", "Graminoid", "Woody", "Litter")
- `freeze_batchnorm`: Boolean flag that determines whether batch normalization layers are frozen during training.
