# Coders of Bangalore – Social Media Data Analysis

This project performs exploratory analysis on a raw dataset (`final.txt`) containing social-media statistics of multiple creators.
Using Python, the notebook extracts useful insights such as:

* Who has the **maximum posts**
* Who has the **maximum followers**
* Who follows the **most people**
* Total **number of categories**
* Who has the **minimum followers**
* Who has the **minimum posts**
* Who follows the **least people**

## Project Overview

The dataset (`final.txt`) contains text-based details of different social-media profiles.
The notebook parses the text, structures the data, and answers key analytical questions.

The analysis includes:

* Text processing
* Chunking unstructured data
* Parsing profile metrics
* Calculating key comparisons
* Returning the required insights

## Repository Structure
.
├── coders_of_banglore.ipynb   # Main Jupyter Notebook
├── final.txt                  # Raw text dataset
└── README.md                  # Project documentation

## Features

* Cleans and processes raw, unstructured text data
* Extracts number of posts, followers, and following count
* Identifies profiles with maximum/minimum statistics
* Provides category-level insights
* Fully implemented using plain Python (no external libraries required)

---

## Technologies Used

| Purpose              | Technology                                       |
| -------------------- | ------------------------------------------------ |
| Notebook Environment | Jupyter Notebook                                 |
| Programming Language | Python                                           |
| Data Parsing         | Built-in Python methods (`split`, `strip`, etc.) |

---

## How to Run

1. Clone or download this repository
2. Place the `final.txt` file in the same directory as the notebook
3. Open the notebook:

jupyter notebook coders_of_banglore.ipynb

4. Run all cells to see the results


## Future Improvements

* Convert text into structured CSV/JSON
* Add visualizations (bar charts, pie charts)
* Build a small dashboard
* Enable automatic scraping of live data

