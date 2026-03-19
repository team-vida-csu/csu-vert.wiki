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
### Data Config
Defines how the dataset is loaded, split, sampled, and fed into the training pipeline. This configuration controls patch extraction, caching, data loader performance, and class balancing to ensure efficient and stable training.

**Dataset & Splitting**
- `root_dir`: Root path to the dataset.
- `train_val_split`: Fraction of data reserved for validation.
- `split_seed`: Seed for deterministic train/validation splits.

**Patch Extraction**
- `patch_size`: Size of square patches extracted from the image.
- `overlap`: Overlap between adjacent patches to reduce edge artifacts.
- `train_ignore_edge_band`/`val_ignore_edge_band`: Number of pixels near borders ignored during training/validation.
- `rotate_mask_if_swapped`: Ensures masks remain aligned if width/height are swapped during preprocessing.

**Caching**
- `train_cache_capacity / val_cache_capacity`: Number of samples cached in memory to reduce disk I/O during training and validation.

**Data Loading Performance**
- `num_workers_train / num_workers_val`: Number of parallel workers for data loading.
- `prefetch_factor_train / prefetch_factor_val`: Number of batches prefetched per worker.
- `pin_memory`: Enables faster GPU transfer by using pinned (page-locked) memory.

**Batching**
- `train_batch_size / val_batch_size`: Number of samples per batch during training and validation.

**Class Balancing / Sampling**
- `class_index_min_pixels`: Minimum number of pixels required for a class to be considered present in a patch.
- `class_sampler_per_class`: Number of samples drawn per class to balance class representation during training.
