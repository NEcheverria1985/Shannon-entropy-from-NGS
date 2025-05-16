# Shannon-entropy-from-NGS

To quantify the nucleotide diversity at each genomic position, we calculated the normalized Shannon entropy from aligned sequencing data. For each sample, the corresponding BAM file was analyzed using custom Python scripts. The aligned reads were processed using the pysam library to iterate through all positions in the mapped reference sequence. At each position, nucleotide counts (A, C, G, T) were obtained from non-deletion, non-skipped reads. Bases with frequencies below 1% were excluded to minimize noise from sequencing errors. The Shannon entropy was then computed from the filtered base frequencies and normalized by dividing by the theoretical maximum entropy possible for the given number of base categories. This procedure was repeated for each covered position, and the resulting entropy values were aggregated per sample. All results were compiled into a matrix format for downstream analysis and visualization. A scatter plot was generated to display the distribution of normalized entropy values across samples. All computations and visualizations were performed using Python libraries including pandas, numpy, scipy, and matplotlib


The script processes multiple aligned sequencing datasets (BAM files) to compute and visualize normalized Shannon entropy at each genomic position, which serves as a proxy for nucleotide diversity. It is designed to:

* Filter out low-frequency base variants.

* Quantify the randomness or diversity at each position.

* Normalize this value.

* Summarize and visualize entropy values per sample.

# 🧪 Step-by-Step Workflow

  # 1. Setup and Sample Configuration
The script defines:

A path where the data files are located.

A dictionary of samples with associated BAM files, reference contigs, and unique sample identifiers.

  # 2. Entropy Calculation Loop (per sample)
For each BAM file:

Opens the BAM file using pysam.

Iterates over all positions (using pileup) for a specified reference contig.

For each position:

Counts occurrences of A, C, G, T.

Calculates the frequency of each base.

Filters out any base with a frequency < 1%.

Computes the Shannon entropy on the remaining frequencies.

Normalizes the entropy by dividing by the theoretical maximum entropy (based on the number of bases passing the 1% threshold).

Appends the normalized entropy value for each position to a list.

  # 3. Data Aggregation

Collects all entropy values per sample in a dictionary.

Converts this dictionary into a pandas DataFrame (where each column is a sample and each row is a genomic position).

Saves the DataFrame as an Excel file.

  #  4. Visualization (Scatter Plot)

For each sample, all normalized entropy values are plotted as dots on a scatter plot (sample name on the X-axis).

The Y-axis shows the entropy values (range fixed from 0 to 0.2).

Saves the plot as a PNG image file.

# 📦 Output Files

* normalized_entropy_values.xlsx: Table of normalized entropy values for each position per sample.

* normalized_entropy_distribution_plot.png: Scatter plot showing entropy distributions across samples.
