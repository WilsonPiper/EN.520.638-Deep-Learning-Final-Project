# Pet breed classification

This is the project for EN.520.638 Deep Learning. We did experiments on the 37-class Oxford-IIIT Pet dataset using CNNs, augmentation, and ResNets. 

## Notebooks

- [CNN_Pooling_Comparison](notebooks/CNN_Pooling_Comparison.ipynb): compares local and global average pooling, with and without dropout on baseline CNN.
- [CNN_Augmentation_Ablation](notebooks/CNN_Augmentation_Ablation.ipynb): tests eight combinations of flip, rotation, and color jitter.
- [CNN_Data_Efficiency](notebooks/CNN_Data_Efficiency.ipynb): compares augmentation on 25%, 50%, and 100% of the training data.
- [ResNet_Stagewise_Experiments](notebooks/ResNet_Stagewise_Experiments.ipynb): compares image size, depth, pooling, batch size, augmentation, and dropout, with per-breed error analysis.

## Run the notebooks

Obtain the Oxford-IIIT Pet from image archive, a GPU is recommended for running the notebook. 

- **Pooling:** Put `oxford_pets_64x64.npz` or `Oxford_IIIT_Pet_Kaggle.zip` in the Drive folder specified by `project_dir`. The notebook creates the NPZ from the ZIP if needed.
- **Augmentation and data efficiency:** The notebooks download the dataset with Kaggle by default. Alternatively, set `LOCAL_ZIP` to an uploaded archive. Download the results ZIP from the final cell.
- **ResNet:** Extract the images and set `DATA_ROOT` in the first cell to the folder containing `images`. Results are saved under `outputs/resnet_stagewise/`; copy them before ending a Colab session.

For local Jupyter, install [`requirements.txt`](requirements.txt) with `pip install -r requirements.txt`. Update the data paths.

