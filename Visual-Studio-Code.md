
# Visual Studio Code (VS Code)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Visual_Studio_Code_1.35_icon.svg/512px-Visual_Studio_Code_1.35_icon.svg.png" width=300>

[Visual Studio Code](https://en.wikipedia.org/wiki/Visual_Studio_Code), commonly referred to as _VS Code_, is an [integrated development environment](https://en.wikipedia.org/wiki/Integrated_development_environment) developed by Microsoft for Windows, Linux, macOS, and web browsers. Features include support for debugging, syntax highlighting, intelligent code completion, snippets, code refactoring, and embedded version control with Git.

## VS Code Pointers

* [VS Code Website](https://code.visualstudio.com/)
* [VS Code Documentation](https://code.visualstudio.com/docs)
* [VS Code Github](https://github.com/microsoft/vscode/blob/main/README.md)

## Running VS Code options 

There are at least two options to run VS Code:
* Online: [Github Codespaces](https://github.com/features/codespaces) | [Getting started with Github Codespaces](https://docs.github.com/en/codespaces/quickstart) 
* Local: [VS Code Download](https://code.visualstudio.com/Download) 

***

## Introduction

### VSCode overview and installation

Visual Studio Code (VSCode) is a popular, free source-code editor developed by Microsoft. Here's an overview and installation guide:

**Overview**

- Lightweight yet powerful code editor with built-in debugging support, Git integration, and syntax highlighting
- Extensive marketplace with thousands of extensions to add functionality
- Supports multiple programming languages and frameworks
- Features intelligent code completion, linting, and integrated terminal

**Installation Steps**

1. Visit [code.visualstudio.com](http://code.visualstudio.com)
1. Download the appropriate version for your operating system (Windows, macOS, or Linux)
1. Run the installer and follow the installation wizard
1. Launch VSCode after installation

After installation, you can customize VSCode by:

- Installing extensions for your preferred programming languages
- Configuring settings to match your coding preferences
- Setting up keyboard shortcuts

### Healthcare-specific extensions (Python, Jupyter, CSV viewers)

Here are some useful VSCode extensions for healthcare and biomedical data analysis:

**Data Analysis Extensions**

- [Python](https://code.visualstudio.com/docs/languages/python): Essential for [data processing](https://en.wikipedia.org/wiki/Data_processing), [data analysis](https://en.wikipedia.org/wiki/Data_analysis), and [data visualization](https://en.wikipedia.org/wiki/Data_visualization) in healthcare.
- [R](https://code.visualstudio.com/docs/languages/r): [programming language](https://en.wikipedia.org/wiki/Programming_language) for [statistical computing](https://en.wikipedia.org/wiki/Statistical_computing) and [data visualization](https://en.wikipedia.org/wiki/Data_and_information_visualization). 
- [Jupyter Notebooks](https://code.visualstudio.com/docs/datascience/jupyter-notebooks): For interactive data analysis and visualization
- [Rainbow CSV](https://open-vsx.org/extension/mechatroner/rainbow-csv): For opening comma (`.csv`), tab (`.tsv`), semicolon, and pipe-separated values files.
- [Excel Viewer](https://marketplace.visualstudio.com/items?itemName=GrapeCity.gc-excelviewer): For handling patient and clinical data spreadsheets.
- [YAML](https://en.wikipedia.org/wiki/YAML): For configuration files.
- [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph): For visualizing [Git](https://en.wikipedia.org/wiki/Git) history.
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - For enhanced Git capabilities.
- [SQLite Viewer](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer): For managing healthcare databases.

**Bioinformatics Extensions**

- [Nextflow](https://en.wikipedia.org/wiki/Nextflow): For managing bioinformatics workflows and pipelines.
- [SnakeMake](https://snakemake.github.io/): For automating data analysis workflows.
- [Markdown/GitHub Wiki Support](https://en.wikipedia.org/wiki/Markdown): For documentation and collaboration.

**Visualization Extensions**

- [Matplotlib](https://en.wikipedia.org/wiki/Matplotlib) and [Seaborn](https://seaborn.pydata.org/) Integration: For creating statistical plots and visualizations.
- [Ggplot2](https://en.wikipedia.org/wiki/Ggplot2): [data visualization](https://en.wikipedia.org/wiki/Data_visualization) [package](https://en.wikipedia.org/wiki/R_package) for the [statistical programming](https://en.wikipedia.org/wiki/Computational_statistics) language [R](https://en.wikipedia.org/wiki/R_(programming_language)).
- [Plotly](https://en.wikipedia.org/wiki/Plotly): For interactive medical data visualization.



## Basic Setup 

### Creating a healthcare project workspace

A well-organized workspace improves collaboration and reproducibility in clinical research:

1. Create a structured project folder:
```
healthcare-project/
├── data/
│   ├── raw/                 # Original unmodified data
│   ├── processed/           # Cleaned and preprocessed data
│   └── external/            # External reference data
├── notebooks/               # Jupyter notebooks for exploration and analysis
├── src/                     # Source code for use in this project
│   ├── __init__.py
│   ├── data/                # Scripts for data processing
│   ├── features/            # Scripts for feature engineering
│   ├── models/              # Scripts for training models
│   └── visualization/       # Scripts for creating visualizations
├── models/                  # Trained models
├── reports/                 # Generated analysis reports
│   └── figures/             # Generated graphics and figures
├── environment.yml          # Environment definition
├── requirements.txt         # Package dependencies
├── README.md                # Project documentation
└── .gitignore               # Files to ignore in version control

```

2. Open the workspace in VSCode:

- Launch VSCode
- Select File > Open Folder
- Navigate to your healthcare-project folder and click "Open"

3. Configure workspace settings for healthcare data:

- Create a `.vscode` folder in your project root
- Add a `settings.json` file with healthcare-specific settings:

```
{
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "python.formatting.provider": "black",
    "editor.formatOnSave": true,
    "files.exclude": {
        "**/__pycache__": true,
        "**/.pytest_cache": true
    },
    "python.testing.pytestEnabled": true,
    "terminal.integrated.env.windows": {
        "PYTHONPATH": "${workspaceFolder}"
    },
    "[csv]": {
        "editor.maxTokenizationLineLength": 0
    },
    "csv-preview.formatValues": true
}

```

### Setting up Python environment with healthcare libraries

Healthcare data science requires specific libraries for handling medical data formats, analysis, and visualization:

1. Create a Virtual Environment
Option 1: Using venv (built-in):
```
# In the VSCode terminal (Ctrl+`)
python -m venv venv
```
Option 2: Using Conda (recommended for more complex dependencies):
```
conda create -n healthcare-project python=3.10
conda activate healthcare-project
```
2. Install Essential Healthcare Libraries
Create a requirements.txt file in your project root with these healthcare-specific packages:
```
# Core data science
numpy==1.24.3
pandas==2.0.2
scipy==1.10.1
matplotlib==3.7.1
seaborn==0.12.2
jupyter==1.0.0

# Healthcare-specific
pydicom==2.3.1       # For medical imaging
nibabel==5.1.0       # For neuroimaging
biopython==1.81      # For genomic sequences
pyedflib==0.1.31     # For EEG/ECG data
clinicalnlp==1.0.0   # For clinical text processing

# Machine learning
scikit-learn==1.2.2
tensorflow==2.12.0   # For deep learning on medical images
torch==2.0.1         # Alternative for deep learning
xgboost==1.7.5       # For gradient boosting

# Healthcare ML-specific
lifelines==0.27.4    # For survival analysis
statsmodels==0.14.0  # For epidemiological models
missingno==0.5.2     # For handling missing values

# Visualization
plotly==5.15.0       # For interactive medical plots
dash==2.10.2         # For building clinical dashboards

# Data validation and privacy
great-expectations==0.16.13  # Data quality
presidio-analyzer==2.2.32    # PHI detection
faker==18.11.2               # Generate synthetic data

# Project management
python-dotenv==1.0.0  # For environment variables
```

Next, install these packages
```
pip install -r requirements.txt
```

3. Environment Configuration
Create an `environment.yml` file for Conda users:
```
name: healthcare-project
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.10
  - numpy=1.24.3
  - pandas=2.0.2
  - matplotlib=3.7.1
  - seaborn=0.12.2
  - scikit-learn=1.2.2
  - jupyter=1.0.0
  - pip=23.1.2
  - pip:
    - pydicom==2.3.1
    - nibabel==5.1.0
    - biopython==1.81
    - lifelines==0.27.4
    - plotly==5.15.0
    - presidio-analyzer==2.2.32
```

### Configuring version control for collaborative clinical research




## Hands-on Exercise: Patient Data Analysis

### Import anonymized patient dataset

### Write code to filter patients by diagnosis categories

### Calculate basic statistics on patient demographics

### Visualize treatment outcomes



***

Created: 04/29/2025 (C. Lizárraga)

Updated: 04/29/2025 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)




