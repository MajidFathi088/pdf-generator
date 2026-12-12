# PDF Notebook Generator

A Python automation script built with **FPDF** and **Pandas** that reads a list of topics and page counts from `topics.csv` and generates a formatted, multi-page lined A4 PDF notebook (`output.pdf`).

## Features
- Reads section titles and page counts dynamically from `topics.csv`
- Generates A4 pages with bold section headers, horizontal ruled writing lines, and italicized right-aligned footers
- Automatically adds continuation pages matching each topic's configured page count

## Tech Stack
- Python
- `fpdf`
- `pandas`

## Setup & Usage
1. Install dependencies:
   ```bash
   pip install fpdf pandas
   ```
2. Edit `topics.csv` with your desired `Topic` and `Pages` columns.
3. Run the generator:
   ```bash
   python main.py
   ```
   The generated PDF is saved to `output.pdf`.
