# Jiekai Hu · 胡杰凯

I'm an Applied Physics undergraduate at Zhejiang University of Technology. I study how electrons move in plasma wakefields and how their transverse oscillations produce betatron radiation.

## Computational plasma physics

I use Python and FBPIC to analyze particle trajectories and electromagnetic fields in particle-in-cell (PIC) simulations. Two questions guide my work.

- **How sensitive is a result to numerical settings?** I vary grid spacing and particle sampling separately to see which changes affect a diagnostic.
- **What can a beam average hide?** I compare the transverse size of the full bunch with the size of individual longitudinal slices.

### Can the head of a beam expand while the overall width stays constant?

Yes. Consider a synthetic bunch with two regions that share the same transverse centroid. The head carries 20% of the charge. The remaining 80% contracts just enough to offset the expansion of the head.

| Transverse rms width | Initial | Final |
| --- | ---: | ---: |
| Head | 1.000 µm | 1.400 µm |
| Rest of the bunch | 1.000 µm | 0.872 µm |
| Full bunch | 1.000 µm | 1.000 µm |

The head expands by **40%**. A plot of the full bunch width alone would miss that change. With a common centroid, the charge-weighted average of the regional **variances** gives the full variance.

<details>
<summary>Reproduce the example in Python</summary>

All widths are in micrometers. This calculation uses synthetic values and the Python standard library.

```python
from math import isclose, sqrt

head_fraction = 0.2

def bunch_width(head, rest):
    return sqrt(head_fraction * head**2 + (1 - head_fraction) * rest**2)

initial = bunch_width(1.0, 1.0)
head_final = 1.4
rest_final = sqrt((initial**2 - head_fraction * head_final**2) / (1 - head_fraction))
final = bunch_width(head_final, rest_final)

assert isclose(initial, final)
print(f"Rest of bunch: {rest_final:.3f} µm")
print(f"Full bunch: {initial:.3f} -> {final:.3f} µm")
```

If the regions have different centroids, their offsets from the full bunch centroid also contribute to the variance.

</details>

## PhysicsBench-PIC · Proposed study

I plan to test how language models interpret scientific evidence. For the example above, I would first show a model only the full bunch widths and ask whether the head expanded. The evidence is insufficient. I would then provide the regional widths and check whether the model identifies and quantifies the expansion.

I want to measure how often models make unsupported claims and whether a short checklist for units, assumptions, and missing evidence helps.

**Tools I use** · Python, FBPIC, HDF5, MATLAB, C
