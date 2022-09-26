[*Li et. al*](https://www.nature.com/articles/s41592-021-01331-z) introduced spectral entropy and demonstrated spectral entropy can outperform cosine similarity in spectra similarity measurement. We incorporated spectral entropy as well as dot product and normalized Euclidean mass error in the IDSL.FSA package to provide multi-dimensional comparison between two fragmentation spectra.

## Spectral Entropy

$$ S = - \sum_{p}I_p  ln(I_p) $$

$$ EntropySimilarity = 1 - {2S^{lib:exptl} - S^{lib} - S^{exptl} \over ln⁡4} $$

## Cosine Similarity

$$ CosineSimilarity = \sum_{i=1}^{NP} frac{I_i^{lib}I_i^{exptl}}/{\sqrt {sum_{i=1}^{NP} I_i^{lib}}}}}{\sqrt {sum_{i=1}^{NP} I_i^{exptl}} $$

## Normalized Euclidean Mass Error (NEME)

$$ NEME = \sqrt {{\sum_{i = 1}^{NP}\left(M_i^{lib} - M_i^{exptl}\right)^2}/{NP}} $$

## Citation

Li, Y., Kind, T., Folz, J., Vaniya, A., Mehta, S.S. Fiehn, O. [Spectral entropy outperforms MS/MS dot product similarity for small-molecule compound identification](https://www.nature.com/articles/s41592-021-01331-z). *Nature Methods*, **2021**, *18(12)*, 1524-1531.