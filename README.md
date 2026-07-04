<div align="center">
  <h1>🍿 Netflix Content Analysis</h1>
  <p>A comprehensive Exploratory Data Analysis (EDA) on Netflix Movies and TV Shows dataset.</p>

  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Jupyter-F37626.svg?&style=for-the-badge&logo=Jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
</div>

## 📖 Overview

This project provides an in-depth data analysis of Netflix's content library. It uses Python and popular data science libraries (Pandas, Matplotlib, Seaborn) to uncover insights about the types of content, release years, ratings, and genre distributions available on the platform.

## 📂 Project Structure

```text
Netflix_Analysis/
├── Netflix_Content_Analysis.ipynb   # Main Jupyter Notebook with EDA
├── data/
│   └── netflix_titles.csv           # Raw dataset
├── requirements.txt                 # Python dependencies
└── README.md                        # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed. You can install the required dependencies using `pip`:

```bash
pip install -r requirements.txt
```

### Running the Notebook

1. Clone this repository to your local machine.
2. Launch Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook
   ```
3. Open `Netflix_Content_Analysis.ipynb` and run the cells.

> [!NOTE]
> **Important**: The notebook was originally created in Google Colab. The dataset path inside the notebook might be pointing to `/content/Datasets/Netflix_Titles Dataset/netflix_titles.csv`. When running locally, you may need to update this path in the pandas `read_csv` call to point to `data/netflix_titles.csv`.

## 📊 Dataset

The dataset used in this project is the **Netflix Movies and TV Shows** dataset, which consists of listings of all the movies and tv shows available on Netflix, along with details such as cast, directors, ratings, release year, duration, etc.

## 💡 Key Features
- **Data Cleaning**: Handling missing values and formatting columns.
- **Exploratory Data Analysis (EDA)**: Understanding content trends over the years.
- **Visualizations**: Generating intuitive plots to visualize ratings, genres, and countries with the most content.
- **Word Clouds**: Creating word clouds based on movie and show descriptions.

## 🎯 Key Insights
- **Content Strategy**: Netflix is heavily focused on Movies (~70%), with a massive surge in content additions between 2016-2019. Furthermore, 75% of Netflix Originals are Movies.
- **Global Dominance**: While the US is the top producer, the platform is heavily international. India is a massive contributor for Movies, whereas the UK and Japan are the second and third largest producers of TV Shows.
- **Target Audience**: The content library is skewed towards mature audiences (`TV-MA`, `TV-14`), with `TV-MA` experiencing the most rapid growth since 2016.
- **Content Format**: Dramas and Comedies are universally popular. Most movies stick to a standard 90-120 minute runtime, and the vast majority of TV shows only last for a single season.
- **Directors**: Approximately 20% of the content lacks director metadata. Among the identified directors, Jan Suter, Raúl Campos, and Marcus Raboy are the top contributors.

## 🤝 Contributing
Feel free to fork this project, open issues, and submit pull requests if you have any ideas to improve the analysis or add new visualizations!
