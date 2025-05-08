# 📝 Project Title

**Brief one-line description of the project.**

---

## 📌 Table of Contents

1. [Overview](#overview)
2. [What has been done so far](#What has been done so far)
3. [Installation](#installation)
4. [Architecture](#architecture)
5. [Modules / Features](#modules--features)
6. [Contributing](#contributing)
7. [License](#license)

---

## 📖 Overview

Enricher is supposed to find missing information about NAF alumni that are already in their database.

---
#What has been done so far

Successfully finds the person of interest in Crawler and Analyzer table
Is able to search for the POI on LinkedIn and retreives the Linkedin profile link
Is able to save the HTML version of the Linkedin profiles in a file and store the name and profile URL in the database. 

---
## 🛠️ How to run it

Step-by-step guide to set up the project locally.

```bash
#Run the typescript file

npx ts-node enricher.ts 

# Install dependencies

npm install

# Navigate into the directory
cd your-repo
---
# What does the component do
searches the person in crawler_data, if not found, we can search for the person in Linkedin using selenium
# How does the component work

