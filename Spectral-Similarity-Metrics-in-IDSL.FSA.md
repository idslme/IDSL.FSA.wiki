Li *et., al.* introduced [spectral entropy](https://www.nature.com/articles/s41592-021-01331-z) and demonstrated that spectral entropy can outperform dot product (also known as cosine similarity) in spectra similarity measurement. We incorporated spectral entropy as well as dot product and [normalized Euclidean mass error (NEME)](https://pubs.acs.org/doi/10.1021/acs.analchem.2c00563) in the IDSL.FSA package to provide multi-dimensional comparison between two fragmentation spectra.

## Spectral Entropy Similarity
Spectral entropy measurement includes all matched and unmatched peaks.

$$ S = - \sum_{p}I_p  ln(I_p) $$

where $I_p$ values represent normalized intensities $(\sum I_p = 1)$.

$$ EntropySimilarity = 1 - {2S^{lib:exptl} - S^{lib} - S^{exptl} \over ln⁡4} $$

## Cosine Similarity (Dot Product)
Cosine similarity measurement can only take into account peaks from the reference spectra.

$$ CosineSimilarity = \sum_{i=1}^{NP} \frac{I_i^{lib}I_i^{exptl}}{{\sqrt {\sum_{i=1}^{NP} I_i^{lib}}}{\sqrt {\sum_{i=1}^{NP} I_i^{exptl}}}}$$

where $I_i$, $NP$, superscripts of $lib$ and $exptl$ values represent peak intensities, number of peaks, and *library* and *experimental* fragmentation patterns, respectively.

## Normalized Euclidean Mass Error (NEME)
Normalized Euclidean mass error (NEME) is a new metric which uses resolution power of High-resolution mass spectrometry (HRMS) instruments to evaluate quality of spectra matching. NEME is able to only take into account matched peaks.

$$ NEME = \sqrt {{\sum_{i = 1}^{NP}\left(M_i^{lib} - M_i^{exptl}\right)^2}/{NP}} $$

where $M_i$, $NP$, superscripts of $lib$ and $exptl$ values represent peak masses, number of peaks, and *library* and *experimental* fragmentation patterns, respectively.

## Citation

Li, Y., Kind, T., Folz, J., Vaniya, A., Mehta, S.S. Fiehn, O. [Spectral entropy outperforms MS/MS dot product similarity for small-molecule compound identification](https://www.nature.com/articles/s41592-021-01331-z). *Nature Methods*, **2021**, *18(12)*, 1524-1531.

Fakouri Baygi, S., Banerjee S. K., Chakraborty P., Kumar, Y. Barupal, D.K. [IDSL.UFA assigns high confidence molecular formula annotations for untargeted LC/HRMS datasets in metabolomics and exposomics](https://pubs.acs.org/doi/10.1021/acs.analchem.2c00563). *Analytical Chemistry*, **2022**.