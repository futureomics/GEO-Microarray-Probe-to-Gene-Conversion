# GEO-Microarray-Probe-to-Gene-Conversion
Automated Python pipeline for Affymetrix GEO microarray probe annotation, gene symbol conversion, duplicate probe aggregation, and gene-level expression matrix generation.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Bioinformatics](https://img.shields.io/badge/Bioinformatics-Genomics-green)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange)
![BCFtools](https://img.shields.io/badge/Variant%20Calling-BCFtools-purple)
![SnpEff](https://img.shields.io/badge/Annotation-SnpEff-red)
![NGS](https://img.shields.io/badge/NGS-Whole%20Genome%20Sequencing-blue) 

**Automated Affymetrix Microarray Annotation and Gene-Level Expression Matrix Generation Using Python**

## Overview

This project provides an automated Python pipeline for converting Affymetrix microarray probe IDs into gene symbols and generating a gene-level expression matrix from GEO (Gene Expression Omnibus) datasets.

The pipeline uses platform-specific annotation files from NCBI GEO and performs probe-to-gene mapping, annotation filtering, duplicate probe aggregation, and expression matrix generation.

The workflow is designed for downstream bioinformatics applications, including differential gene expression analysis, biomarker discovery, machine learning, functional enrichment, and gene expression visualization.

## Key Features

- Automated download of Affymetrix platform annotation.
- Probe ID to gene symbol conversion.
- GEO expression matrix upload and processing.
- Automatic identification of probe ID columns.
- Handling of unmapped and ambiguous probes.
- Multiple probe aggregation using mean expression.
- Generation of gene-level expression matrices.
- Export results in CSV and Excel formats.
- Google Colab compatibility.

## Workflow

```
GEO Microarray Expression Dataset
             |
             v
     Upload Expression Matrix
             |
             v
  Download GEO Platform Annotation
             |
             v
     Probe ID Identification
             |
             v
      Probe-to-Gene Mapping
             |
             v
     Remove Unmapped Probes
             |
             v
   Remove Ambiguous Assignments
             |
             v
  Aggregate Duplicate Probes
       (Mean Expression)
             |
             v
    Gene-Level Expression Matrix
             |
             v
       Export CSV / Excel
```

## Platform Information

| Parameter             | Description                     |
| --------------------- | ------------------------------- |
| Data source           | NCBI GEO                        |
| Platform              | Affymetrix Human Exon 1.0 ST    |
| Platform accession    | GPL5175                         |
| Programming language  | Python                          |
| Execution environment | Google Colab                    |
| Annotation source     | NCBI GEO platform annotation    |
| Aggregation method    | Mean                            |
| Output                | Gene × Sample expression matrix |

**Important:** Verify that the input dataset uses GPL5175. Other Affymetrix platforms require their corresponding annotation files.

## Input Data

The pipeline accepts a GEO expression matrix in CSV or TSV format.

Example:

| Probe_ID | GSM001 | GSM002 | GSM003 |
| -------- | ------ | ------ | ------ |
| 2315554  | 7.21   | 8.32   | 6.91   |
| 2315633  | 5.12   | 5.43   | 5.76   |
| 2315674  | 6.34   | 6.82   | 6.11   |
| 2315739  | 8.12   | 7.91   | 8.43   |

The first column should contain probe IDs, followed by numerical expression values for each sample.

## Installation

Install the required Python packages:

```
pip install pandas numpy openpyxl requests
```

For Google Colab, install the dependencies directly in a notebook cell.

## Execution

1. Open Google Colab.
2. Upload or paste the pipeline Python script.
3. Run the annotation download step.
4. Upload your GEO expression matrix.
5. Execute the probe-to-gene conversion.
6. Review the mapping statistics.
7. Download the generated gene-level expression matrix.

## Output Files

| Filename                         | Description                        |
| -------------------------------- | ---------------------------------- |
| `GEO_Gene_Level_Expression.csv`  | Final gene-level expression matrix |
| `GEO_Gene_Level_Expression.xlsx` | Excel expression matrix            |
| `Probe_to_Gene_Mapping.csv`      | Probe-to-gene annotation results   |

## Example Output

| Gene_Symbol | GSM001 | GSM002 | GSM003 |
| ----------- | ------ | ------ | ------ |
| ACTB        | 8.45   | 8.72   | 7.98   |
| GAPDH       | 9.12   | 9.45   | 8.96   |
| TP53        | 5.21   | 5.67   | 5.44   |
| EGFR        | 6.82   | 7.12   | 6.45   |

*Illustrative output values.*

## Downstream Applications

The generated gene-level expression matrix can be used for:

- Differential gene expression analysis.
- Identification of disease-associated biomarkers.
- Volcano plot generation.
- Heatmap visualization.
- Gene Ontology (GO) enrichment analysis.
- KEGG pathway enrichment analysis.
- Protein-protein interaction (PPI) network analysis.
- Machine learning-based biomarker discovery.
- Cancer classification and prediction.

## Quality Control and Limitations

- Verify the correct GEO platform accession before annotation.
- Multiple probes may map to the same gene.
- Ambiguous gene assignments are excluded by the current filtering procedure.
- Mean aggregation may mask differences between probes; alternative probe-selection methods may be appropriate.
- Confirm that expression values are appropriately normalized before differential expression analysis.
- The pipeline is designed for gene-level summarization, not raw CEL-file preprocessing.

## Technologies Used

- Python
- Pandas
- NumPy
- Requests
- Google Colab
- NCBI GEO

## Data Source

NCBI Gene Expression Omnibus (GEO):

[https://www.ncbi.nlm.nih.gov/geo/](https://www.ncbi.nlm.nih.gov/geo/)

GPL5175 Platform:

[https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL5175](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL5175)

## Future Enhancements

- Support for multiple Affymetrix platforms.
- Direct GEO accession-based expression matrix retrieval.
- Automatic detection of GEO platform accessions.
- Integration with differential expression analysis.
- Automated volcano plots and heatmaps.
- GO, KEGG and Reactome enrichment.
- Machine learning-based biomarker identification.

## Author

Bioinformatics Research Project

## License

This project is intended for academic, educational, and research purposes. 

### **GitHub repository structure**

GEO-Probe-to-Gene-Conversion/
│
├── README.md
├── GEO_Probe_to_Gene_Conversion.ipynb
├── scripts/
│   └── probe_to_gene.py
│
├── data/
│   ├── input/
│   └── output/
│
├── results/
│   ├── gene_expression.csv
│   └── probe_mapping.csv
│
└── requirements.txt

pandas>=2.0.0
numpy>=1.24.0
openpyxl>=3.1.0
requests>=2.31.0
xlrd>=2.0.1

👩‍🔬 Author
Dr. Nilofer Shaikh

Researcher | Bioinformatics | Computational Biology | Genomics | Multi-Omics Data Analysis

Future Omics — Bioinformatics Made Easy

Google Scholar
YouTube Channel
Subscribe to Future Omics
🤝 Contributions
Contributions, suggestions, and improvements are welcome. Feel free to open an issue or submit a pull request.


⭐ Support
If you find this repository useful, consider giving it a star and sharing it with the bioinformatics research community.

Follow Future Omics — Bioinformatics Made Easy for more bioinformatics pipelines, computational biology tutorials, and genomics workflows.
