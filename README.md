# 🎓 CS50 Projects – Full Solutions

This repository contains my implementations of **CS50 projects and problem sets**, from **Project 0 to the Final Capstone**, plus some extra assignments.  
Each project focuses on algorithms, web development, or AI, showing progressive mastery of Python, Django, Flask, SQL, and JavaScript.  

---

## 📑 Projects Overview

### 🚀 Project 0 – Search
- **Description:** Implements search algorithms (DFS, BFS, A*) to solve mazes.  
- **Problem solved:** Finds optimal routes in a graph/maze.  
- **How it works:** Represents maze as a graph, explores neighbors, and returns the shortest path.  

---

### 📝 Project 1 – Wiki
- **Description:** A Wikipedia-like encyclopedia built with Django.  
- **Problem solved:** Allows browsing, searching, creating, editing, and random page selection.  
- **How it works:** Stores entries as Markdown files, converts to HTML, and uses Django views/templates for CRUD.  

---

### 🛒 Project 2 – Commerce
- **Description:** Online auction platform (like eBay).  
- **Problem solved:** Users can list items, bid, comment, and watch auctions.  
- **How it works:** Django models store listings, bids, and comments; views handle auctions and transactions.  

---

### 📬 Project 3 – Mail
- **Description:** A front-end email client using JavaScript with Django API.  
- **Problem solved:** Enables inbox, sent, archive, and reply features in-browser.  
- **How it works:** JS fetches data from Django JSON API and updates the DOM dynamically.  

---

### 🌐 Project 4 – Network
- **Description:** A social media app (Twitter-like).  
- **Problem solved:** Users can post, follow others, and like posts.  
- **How it works:** Django models handle posts/users; JavaScript updates timelines via API with pagination.  

---

### ✅ Final Project – Capstone (Task Manager)
- **Description:** A Flask-based Task Manager with login, deadlines, categories, and stats.  
- **Problem solved:** Helps users organize tasks, track deadlines, and manage productivity.  
- **How it works:** Flask + SQLite manage user accounts and tasks; Bootstrap provides clean UI with filters and overdue alerts.  

---

## 🔍 Extra Assignments

### Masked Word Predictor
- **Description:** Predicts masked words in a sentence.  
- **Problem solved:** Text completion with AI.  
- **How it works:** Uses a pretrained language model to guess likely words for `[MASK]`.  

### Knights and Knaves Puzzle Solver
- **Description:** AI that solves logic puzzles.  
- **Problem solved:** Determines who is telling the truth or lying.  
- **How it works:** Uses propositional logic and model checking.  

### Shortest Path Implementation
- **Description:** BFS shortest path finder.  
- **Problem solved:** Routing in graphs, maps, or games.  
- **How it works:** Explores nodes level by level until target is reached.  

### Movie Search / Reviews
- **Description:** Django app for searching/reviewing movies.  
- **Problem solved:** Lets users browse movies and leave reviews.  
- **How it works:** Integrates external API for movie data + Django models for reviews.  

---

## ⚙️ How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/your-username/cs50-projects.git
   cd cs50-projects
