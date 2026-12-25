<p align="center"><img src="assets/banner.svg" width="100%" alt="Human Protein Atlas: Locating proteins in cells from four-channel microscope images"></p>

> *A learning project from 2018, kept for reference and no longer maintained. Newer work is on [the project map](https://sharathsrini.github.io/map/).*

Where in a cell does a protein live: the nucleus, the mitochondria, the cell membrane? Each image in the Kaggle Human Protein Atlas challenge is a microscope shot of cells with four stains, and the task is to name every one of 28 locations where the protein of interest appears. One image can have several right answers, so it is a multi-label problem.

### The images

Each sample is four greyscale channels, one per stain. Green is the protein we care about; the other three are landmarks.

<table>
<tr><td width="50%" align="center"><img src="RGBY_1.png" width="100%" alt="All four channels combined"><br><sub>All four channels combined</sub></td><td width="50%" align="center"><img src="RGB_1.png" width="100%" alt="Red, green and blue only"><br><sub>Red, green and blue only</sub></td></tr>
</table>

| Channel | Stains |
|---|---|
| Green | The target protein |
| Blue | Nucleus |
| Red | Microtubules |
| Yellow | Endoplasmic reticulum |

### How it works

```mermaid
flowchart LR
    I["4-channel image"] --> R["Resize to 299×299<br/>+ Gaussian noise"]
    R --> V["VGG16<br/>ImageNet weights"]
    V --> D["Dense 128<br/>dropout 0.5"]
    D --> S["28 sigmoid outputs"]
    S --> T(["Every location<br/>above threshold"])
```

A sigmoid per class rather than one softmax lets the model say yes to several locations at once. Trained with Adam at 1e-4, batch 64, on up to 15,000 images with 1,000 held out.

### Run it

```bash
pip install tensorflow keras numpy pandas scikit-image matplotlib jupyter
jupyter notebook V_1.0.ipynb
```

Download the data from the Kaggle competition page first. The notebook switches between VGG16, ResNet, Inception, Xception and DenseNet with one setting.

### Credits

Written for the 2018 Kaggle competition [Human Protein Atlas Image Classification](https://www.kaggle.com/c/human-protein-atlas-image-classification). The images are from the [Human Protein Atlas](https://www.proteinatlas.org/). Parts of the exploration follow notebooks that other participants shared there.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
