# Stratified Conformal Prediction for Neural Fluid Surrogates

Code for the paper "Stratified Conformal Prediction for Neural Fluid Surrogates: Spatially Adaptive Uncertainty Quantification Framework" by A.F.M. Farhad, Tanvir Hossen Ekra, Md. Tanvir Azmain and Ashraf Mahmud Rayed.

| Notebook | Flow |
|---|---|
| `cavity.ipynb` | Lid-driven cavity |
| `cylinder.ipynb` | Flow around a cylinder |

## Data and models

1. Download the cavity and cylinder data from [CFDONEval](https://github.com/Sysuzqs/CFDNNEval).
2. Download the four trained models (`.pt`) from the [Releases](../../releases) page of this repository.
3. Put the files in Google Drive like this:

```
MyDrive/
  cavity/
    cavity_train.hdf5
    cavity_dev.hdf5
    cavity_test.hdf5
  cylinder/
    cylinder_train.hdf5
    cylinder_dev.hdf5
    cylinder_test.hdf5
  best_fno_cavity1.pt
  best_unet_cavity1.pt
  best_fno_cylinder_cp.pt
  best_unet_cylinder_cp.pt
```

## How to run

1. Open a notebook in Google Colab and select a GPU.
2. If your files are in another folder, change `DATA_DIR` in the first cell.
3. Choose "Run all".



The notebooks were run with PyTorch 2.14.1 and NumPy 2.4.6. They also need SciPy, scikit-learn, h5py and Matplotlib.



To train the models again, set `RETRAIN = True` in both training cells, and first move the `.pt` files out of Google Drive and `/content`.



U-Net coverage and widths may differ slightly (by less than 1%) from the paper, which reports an earlier run.




## Credits

- Data, and the data loaders the notebooks adapt: [CFDONEval](https://github.com/Sysuzqs/CFDNNEval) (MIT License, © 2024 Hongji Li). See `LICENSE-CFDONEval`.
- FNO model: adapted from CFDONEval, based on [fourier_neural_operator](https://github.com/zongyi-li/fourier_neural_operator) (MIT License, © 2020 Zongyi Li). See `LICENSE-FNO`.
- U-Net: after Ronneberger et al. (2015), with GroupNorm and GELU.

## Citation

The citation will be added when the paper is published.
