# RareLSD: A Database of Lysosomal Enzymes Associated with Rare Diseases

Welcome to the official repository and documentation overview for **RareLSD**, a manually curated database dedicated to lysosomal enzymes and their associated rare disorders. This platform integrates clinical, biochemical, and structural data to facilitate the study of lysosomal storage disorders (LSDs) and assist in the rational design of therapeutic interventions.

**Web Server:** [https://webs.iiitd.edu.in/raghava/rarelsd/](https://webs.iiitd.edu.in/raghava/rarelsd/)

## Citation

Akhter, S., Kaur, H., Agrawal, P., & Raghava, G. P. S. (2019). 
**RareLSD: a manually curated database of lysosomal enzymes associated with rare diseases.** *Database*, 2019, baz112. 
[https://doi.org/10.1093/database/baz112](https://doi.org/10.1093/database/baz112)

The dataset can be also found on Zenodo (https://doi.org/10.5281/zenodo.20079096)

## About the Database

RareLSD was developed to address the lack of a centralized repository for the proteins involved in lysosomal storage defects. These rare monogenic disorders, caused by the malfunctioning of hydrolytic enzymes within the lysosome, lead to the toxic accumulation of undegraded substrates. RareLSD provides a one-stop compendium for researchers to understand these biocatalysts from a molecular and clinical perspective.

The database integrates data from:
* **Primary Literature:** Information curated from over 1,500 research articles and patient case reports.
* **External Repositories:** Data integrated from **OMIM**, **UniProt**, **GeneCards**, **MalaCards**, and **PubChem**.
* **Structural Data:** Protein structures sourced from the **PDB** or predicted using **Phyre2**.

## Key Features

### Comprehensive Dataset
* **63 Unique Enzymes:** Detailed profiles of human lysosomal enzymes, including sequence, catalytic residues, and optimal pH/temperature.
* **93 Associated Disorders:** Comprehensive information on rare diseases like Gaucher, Fabry, and Pompe disease.
* **Clinical Parameters:** Data on inheritance patterns (autosomal recessive, X-linked), age of onset, and specific organs affected.

### Rich Annotations
Each record includes:
* **Biochemical Assays:** Information on confirmatory assays and active inhibitors curated from PubChem.
* **Genetic Insights:** Information on gene names, cytogenetic locations, single nucleotide polymorphisms (SNPs), and prevalence data.
* **Structural Insights:** Experimentally determined or predicted 3D structures with secondary structure compositions (helices, sheets, coils).
* **Therapeutic Data:** Currently available FDA-approved drugs (e.g., Fabrazyme, Cerezyme) and drugs under clinical trials.

### Built-in Tools
* **Search Modules:** Simple and advanced search facilities supporting Boolean operators for complex data mining.
* **Sequence Similarity:** Integrated **BLAST** and **Smith-Waterman** algorithms for similarity-based searches against database sequences.
* **Pattern Mapping:** Tool for searching specific peptide patterns against the enzyme sequences in the database.



## Overview



RareLSD is organized into four main functional modules:
1.  **LSD Category:** Classification based on the accumulated metabolite (e.g., mucopolysaccharidosis, lipofuscinosis).
2.  **Family Browser:** Navigation based on enzyme families such as glycoside hydrolases, proteases, and sulfatases.
3.  **Disorder Browser:** Sorting by inheritance patterns, affected organ systems (e.g., nervous system, skeletal system), and age of onset.
4.  **Bioassay Module:** Detailed assay cards for 49 enzymes, providing activity status and confirmatory results.



## Applications

* **Drug Discovery:** Identifying enzyme inhibitors and active sites for the development of new therapeutic candidates.
* **Clinical Research:** Utilizing case reports and pedigree information to understand genotype-phenotype correlations.
* **Structural Biology:** Accessing predicted and experimental structures for molecular docking and simulation studies.

## Contact & Authors

**Prof. G.P.S. Raghava**
raghava@iiitd.ac.in
Department of Computational Biology, Indraprastha Institute of Information Technology (IIIT-Delhi), New Delhi, India.

## License

This is an Open Access article distributed under the terms of the **Creative Commons Attribution License (CC BY 4.0)**.
