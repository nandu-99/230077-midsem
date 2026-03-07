# Toy Dataset Generation

For this Mid-Semester examination (Part B), the datasets are obtained directly via artificial generation using `scikit-learn`.

## Usage
The `make_moons` dataset is used throughout the notebooks to dynamically generate the two-dimensional toy dataset.
Since the data is generated at runtime via `sklearn.datasets.make_moons`, there are no static data files located in this directory.

Example generation:
```python
from sklearn.datasets import make_moons
X, y = make_moons(n_samples=200, noise=0.15, random_state=42)
# Convert labels 0, 1 -> -1, 1 for SVM
y = np.where(y == 0, -1, 1)
```
