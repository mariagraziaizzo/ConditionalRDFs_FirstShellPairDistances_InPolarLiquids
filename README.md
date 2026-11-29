# Radial Pair Distribution Functions Conditioned on Dipolar Configuration and First-Shell Pair Distances in Polar Liquids

This notebook analyzes how pair structure in polar liquids depends on the dipolar angular factor $\Delta_{ij}$. It computes

1. Conditional radial pair distribution functions $g(r \mid \Delta_{ij} \in I)$ for four intervals $I$ of the dipolar angular factor.
2. The total radial distribution function $g(r)$ as a reference for comparison.
3. The mean intermolecular distance within the first coordination shell as a function of $\Delta_{ij}$, with error bars estimated from the variation of the per-frame means.

The analysis was applied to molecular dynamics simulations of TIP4P/Ice water. The notebook can also be used for other polar liquids with precomputed dipolar-centre coordinates and molecular dipole vectors in cubic periodic boxes.

## Dipolar angular factor

For a molecular pair $i,j$, the dipolar angular factor is

$$
\Delta_{ij}
= 3(\hat{\mathbf d}_i \cdot \hat{\mathbf r}_{ij})
    (\hat{\mathbf d}_j \cdot \hat{\mathbf r}_{ij})
  - \hat{\mathbf d}_i \cdot \hat{\mathbf d}_j,
$$

where $\hat{\mathbf d}_i$ and $\hat{\mathbf d}_j$ are unit vectors along the molecular dipoles. The vector $\mathbf r_{ij}$ joins the two molecular dipolar centres under the minimum-image convention. Its magnitude gives the pair distance $r_{ij}$, and its direction defines $\hat{\mathbf r}_{ij}$.

For TIP4P/Ice water, the dipolar centre is the midpoint between the positive charge centre, located halfway between the two hydrogen sites, and the negative charge site M.

## Input data

The notebook reads a NumPy `.npz` archive containing the following arrays.

| Key | Shape | Contents |
| --- | --- | --- |
| `positions` | `(n_frames, n_molecules, 3)` | Cartesian coordinates of the molecular dipolar centres |
| `dipole_vectors` | `(n_frames, n_molecules, 3)` | Cartesian components of the molecular dipole vectors |
| `box_lengths` | `(n_frames,)` | Side length of the cubic simulation box for each frame |

Use the same frame and molecule ordering in `positions` and `dipole_vectors`, and the same length unit for the coordinates, box lengths and analysis cutoffs. The notebook normalises the molecular dipole vectors internally.

## Running the notebook

1. Set `input_file` to the path of your `.npz` archive. Adjust the radial cutoff, tail normalisation range, first-shell cutoff and plot labels to match your system and length unit.
2. Rrun all cells in order.

## Analysis conventions

The radial distribution functions are normalised to have a mean of one over the specified tail range. To construct each conditional function, the notebook averages the normalised functions for the $\Delta_{ij}$ bins assigned to interval $I$, weighting each bin by its fraction of the total pair count in that interval.

The four intervals are bounded by $-2$, $-1$, $0$, $1$ and $2$. By default, the notebook uses 30 uniform $\Delta_{ij}$ bins and assigns each bin to an interval by its centre. The boundaries at $-1$ and $1$ therefore fall inside bins.

For each $\Delta_{ij}$ bin, the first-shell mean is calculated over all pairs with $r_{ij}<r_{\min}$, pooled across frames. Error bars are calculated as the sample standard deviation of the per-frame means divided by the square root of the number of contributing frames. A frame contributes if it contains at least one first-shell pair in that bin. The TIP4P/Ice settings use $r_{\min}=0.33$ nm and display bins with at least 2,000 pairs across all frames.

## Reference

Maria Grazia Izzo, *Liquid-liquid phase transitions in dipolar liquids. Insights into Supercooled Water* (2026), https://arxiv.org/abs/2609.02666v3.
