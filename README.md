# CodeBook Data Analysis & Recommendation System

> A Python-based social network data analysis project that demonstrates **JSON data processing, data cleaning, and recommendation systems** using only Python's built-in libraries.

## 📌 Overview

This project simulates a miniature social networking platform called **CodeBook**, where users can connect with friends and like pages. The application performs the complete data processing pipeline—from loading raw JSON data to generating intelligent recommendations.

The project focuses on implementing real-world data science concepts **without using external libraries such as Pandas or NumPy**, making it an excellent exercise in Python fundamentals and algorithmic thinking. 

---

## ✨ Features

* 📂 Load and parse JSON datasets
* 👥 Display users and their social connections
* 🧹 Clean and preprocess messy data
* ❌ Remove invalid and duplicate records
* 🤝 Generate **People You May Know** recommendations using mutual friends
* 📄 Recommend **Pages You Might Like** using collaborative filtering
* 🐍 Built entirely using Python's built-in modules

---

## 🛠️ Technologies Used

* Python 3.x
* JSON Module
* File Handling
* Dictionaries
* Lists
* Sets
* Sorting Algorithms
* Recommendation Algorithms

---

## 📁 Project Structure

```text
CodeBook-Data-Analysis/
│
├── codebook_data.json              # Raw dataset
├── cleaned_codebook_data.json      # Cleaned dataset
├── load_data.py
├── clean_data.py
├── people_you_may_know.py
├── pages_you_might_like.py
├── README.md
└── screenshots/
```

---

## 📊 Project Workflow

```
Raw JSON Data
        │
        ▼
Load Dataset
        │
        ▼
Display User Information
        │
        ▼
Data Cleaning
        │
        ▼
Structured Dataset
        │
        ├──────────────┐
        ▼              ▼
People You         Pages You
May Know           Might Like
        │              │
        └──────┬───────┘
               ▼
     Recommendation Results
```

---

## 🚀 Implemented Modules

### 1. Data Loading

* Reads JSON data from a file.
* Parses user information and page details.
* Displays user connections and liked pages.

---

### 2. Data Cleaning

The cleaning module performs:

* Removes users with missing names
* Eliminates duplicate friend entries
* Removes inactive users
* Removes duplicate pages
* Generates a cleaned dataset for further analysis

---

### 3. People You May Know

This feature recommends potential friends by:

* Finding mutual friends
* Excluding existing friends
* Ranking recommendations based on the number of mutual connections

**Example**

```
User: Amit

Friends:
Priya
Rahul

Recommended:
Sara
```

---

### 4. Pages You Might Like

This recommendation system uses **Collaborative Filtering**.

If two users share similar interests, pages liked by one user are recommended to the other.

**Example**

```
Amit likes:
Python Developers
AI & ML Community

Priya likes:
AI & ML Community
Data Science Enthusiasts

Recommendation for Amit:
Data Science Enthusiasts
```

---

## 💡 Algorithms Used

### People Recommendation

* Graph Traversal
* Mutual Friend Counting
* Ranking by Common Connections

### Page Recommendation

* Collaborative Filtering
* Set Intersection
* Similarity Scoring

---

## 📷 Sample Output

### Users and Connections

```text
Amit (ID:1)
Friends: [2,3]
Liked Pages: [101]

Priya (ID:2)
Friends: [1,4]
Liked Pages: [102]
```

### People You May Know

```text
People You May Know for User 1:

Sara
```

### Pages You Might Like

```text
Pages You Might Like for User 1:

Data Science Enthusiasts
```

---

## 🎯 Learning Outcomes

This project demonstrates practical experience in:

* JSON data processing
* Data cleaning and preprocessing
* Python file handling
* Dictionaries and sets
* Graph-based recommendation systems
* Collaborative filtering
* Algorithm design
* Problem solving with core Python

---

## 📚 Future Improvements

* Add a graphical user interface (GUI)
* Store data in SQLite or MongoDB
* Build REST APIs using Flask or FastAPI
* Integrate machine learning-based recommendation models
* Add user authentication
* Deploy as a web application

---

## 👨‍💻 Author

**Sk. Aamir Sohail**

B.Tech Computer Science & Engineering

Aspiring Data Scientist | AI/ML Enthusiast | Python Developer

---

## ⭐ Acknowledgements

This project was developed as part of the **CodeBook Data Science Assignment**, demonstrating fundamental data analysis and recommendation system concepts using pure Python. The project covers data loading, preprocessing, social graph analysis, and collaborative filtering techniques on a simulated social networking dataset. 
