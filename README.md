# Task-2
# Task Automation with Python Scripts

## Overview

This project demonstrates how **Python can be used to automate simple real-life repetitive tasks**. Automation helps save time and reduce manual effort by allowing scripts to perform routine operations automatically.

The script performs a specific task such as **organizing files, extracting information from text files, or retrieving data from a webpage**. It uses Python’s built-in libraries and simple programming concepts.

---

## Project Goal

The main goal of this project is to build a **Python automation script** that performs one of the following tasks:

1. **Move all `.jpg` files from one folder to another folder.**
2. **Extract email addresses from a `.txt` file and save them into another file.**
3. **Scrape the title of a fixed webpage and store it in a file.**

---

## Features

* Automates repetitive tasks
* Uses simple Python scripts
* Works with files and folders
* Can process text and extract useful information
* Saves results automatically to a file

---

## Technologies Used

* **Python 3**

Python libraries used:

* `os` – for interacting with the operating system and file paths
* `shutil` – for moving files between folders
* `re` – for extracting patterns like email addresses using regular expressions
* `requests` – for retrieving webpage content
* **File Handling** – for reading and writing files

---

## Automation Tasks

### 1. Move `.jpg` Files to Another Folder

This script scans a folder and automatically **moves all image files with `.jpg` extension** to a separate destination folder.

Example use case:

* Organizing downloaded images
* Cleaning up a messy folder

---

### 2. Extract Email Addresses from a Text File

The script reads a `.txt` file and **extracts all email addresses** using regular expressions. The extracted emails are then saved into a new file.

Example use case:

* Collecting contact emails from documents
* Data cleaning

---

### 3. Scrape the Title of a Webpage

This script sends a request to a **fixed webpage URL**, extracts the page **title**, and saves it into a file.

Example use case:

* Monitoring webpage information
* Basic web scraping practice

---

## How to Run the Project

### Step 1: Install Python

Ensure Python 3 is installed.

Check using:

```
python --version
```

---

### Step 2: Install Required Library

For the web scraping task, install `requests`:

```
pip install requests
```

---

### Step 3: Run the Script

Run the Python file:

```
python automation_script.py
```

---

## Example Output

### Email Extraction Example

Input file (`data.txt`):

```
Contact us at support@example.com or admin@test.com
```

Output file (`emails.txt`):

```
support@example.com
admin@test.com
```

---

## Key Concepts Demonstrated

This project demonstrates several important Python concepts:

* **Automation with scripts**
* **File and folder management**
* **Regular expressions for pattern matching**
* **Web requests and data retrieval**
* **Reading and writing files**

---

## Possible Improvements

Future enhancements could include:

* Automating **multiple file types**
* Adding **user input for folder paths**
* Scheduling scripts using **cron jobs or task scheduler**
* Extracting more data from webpages
* Creating a **GUI-based automation tool**

---

## Author

Student Project – Python Task Automation Script
