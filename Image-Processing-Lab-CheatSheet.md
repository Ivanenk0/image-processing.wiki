### Import bibliotek numpy i matplotlib. 
```python
import numpy as np
import matplotlib.pyplot as plt
import skimage as ski
from skimage.transform import resize
from scipy.ndimage import gaussian_filter, correlate
import pywt
```
***
### Inicjalizacja wykresu i prezentacja sygnałów ( subplots , plot , imshow ).

```python
fig, ax = plt.subplots(2,2, figsize=(7,7))
```

```python
ax[0,0].imshow(mono)
ax[0,0].set_title('Mono')
```

```python
ax[0,0].plot(x, y)
```

```python
fig1.savefig("zad_1_result")
```

***
### Próbkowanie funkcji liniowej ( np.linspace ). 

```python
x = np.linspace(start, stop, nr_points)
```
***
### Inicjalizacja nowego wymiaru tablicy ( np.newaxis ). 

```python
two_dimension_sinus = y[:, None] * y[None, :]
# two_dimension_sinus = y[:, np.newaxis] * y[np.newaxis, :]
```
***
### Obliczenie wartości maksymalnej i minimalnej sygnału. 

```python
value_min = np.min(two_dimension_sinus)
value_max = np.max(two_dimension_sinus)
```
***
### Normalizacja przedziałowa. 

```python
two_dimension_sinus -= np.min(two_dimension_sinus)
two_dimension_sinus /= np.max(two_dimension_sinus)
```
***
### Kwantyzacja i zaokrąglenie do liczb całkowitych ( np.rint )

```python
scaled_2bit_img = np.rint(scaled_2bit_img)
```
***
### Zaszumienie sygnału. 

```python
noise = np.random.normal(two_dimension_sinus)
ax[2,0].imshow(noise, cmap='magma')
```
***
### Obliczenie średniej z wielu sygnałów.

```python
n = [50,1000]

for i in range(n[0]):
    noise += np.random.normal(two_dimension_sinus)
```
***
### Wczytywanie obrazu z biblioteki scikit-image.

```python
cat = ski.data.chelsea()
```
***
### Uśrednienie kanałów barwnych obrazu

```python
mono_img = np.mean(img, axis=2)
```
***
### Redukcja rozmiaru obrazu przez podpróbkowanie.

```python

```
***
### Określenie współrzędnych pikseli.

```python

```
***
### Łączenie tabeli ( `np.column_stack` lub `np.concatenate `)

```python

```
***
### Losowanie wartości za pomocą `np.random.choice` .

```python
img = np.random.choice(255, size(50,50))

num_points = 1000
random_indices = np.random.choice(len(coords), size=num_points, replace=False)
```
***
### Generacja wybrakowanego sygnału .

```python
num_points = 1000
random_indices = np.random.choice(len(coords), size=num_points, replace=False)
sampled_coords = coords[random_indices]
sampled_intensities = intensities[random_indices]

ax[1].scatter(sampled_coords[:, 0], sampled_coords[:, 1], c=sampled_intensities, cmap='binary_r')
```