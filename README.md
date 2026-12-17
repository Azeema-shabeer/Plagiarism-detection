# 🔍 PlagiaScope - Plagiarism Detector

![Java](https://img.shields.io/badge/Java-JDK%208%2B-orange?logo=openjdk)
![GUI](https://img.shields.io/badge/GUI-Java%20Swing-blue)
![Status](https://img.shields.io/badge/status-completed-brightgreen)

A desktop application built in **Java Swing** that compares two pieces of text and shows how similar they are, with a percentage score and a colour-coded verdict.

Developed as a semester project for the course **Finite Automata Theory and Formal Language** at SZABIST University.

---

## 📑 Table of Contents
- [Features](#-features)
- [How It Works](#-how-it-works)
- [Verdict Levels](#-verdict-levels)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)
- [Limitations](#-limitations)
- [Authors](#-authors)

---

## ✨ Features
- Two input panels: **Original Text** and **Suspected Text**
- Similarity percentage, matched words, total words and unique tokens
- Colour-coded verdict (red / yellow / green)
- Animated match-ratio progress bar
- Input validation (shows an error if a field is empty)
- **Clear All** button to reset the app
- Modern dark-themed interface

---

## ⚙️ How It Works
1. **Tokenize**: both texts are converted to lowercase and split into words. Any character that is not a letter acts as a separator.
2. **Match**: every word of the original text is checked against the set of words in the suspected text.
3. **Compute**: the similarity score is calculated as:

```
Similarity (%) = (matched words / total words in original text) x 100
```

4. **Verdict**: the score is classified into one of three levels.

---

## 🚦 Verdict Levels

| Similarity | Verdict | Colour |
|------------|---------|--------|
| 70% and above | High plagiarism detected | 🔴 Red |
| 40% - 69% | Moderate similarity | 🟡 Yellow |
| Below 40% | Low similarity | 🟢 Green |

---

## 🚀 Getting Started

### Prerequisites
- Java Development Kit (JDK) 8 or newer. Check with:
  ```bash
  java -version
  ```

### Installation
```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/plagiarism-detection.git

# Go into the project folder
cd plagiarism-detection
```

### Compile and Run
```bash
javac PlagiarismDetector.java
java PlagiarismDetector
```

---

## 🖥️ Usage
1. Paste or type the original text in the left panel.
2. Paste or type the suspected text in the right panel.
3. Click **RUN ANALYSIS**.
4. Read the similarity score, verdict and word statistics in the result card.
5. Click **CLEAR ALL** to start over.

---

## 📁 Project Structure
```
plagiarism-detection/
├── PlagiarismDetector.java   # Main application (GUI + logic)
├── docs/
│   ├── PlagiarismDetection_Report_Final.docx
│   └── PlagiarismDetection_FA_Presentation.pptx
└── README.md
```

---

## 🛠️ Tech Stack
- **Language:** Java
- **GUI:** Java Swing / AWT
- **Data structures:** `HashSet` (Java Collections)
- **Text processing:** Regular expressions

---

## ⚠️ Limitations
- Compares individual words only, not phrases or sentence structure.
- The score is one-directional (how much of the original text appears in the suspected text).
- Only English letters (a-z) are recognised; numbers and other scripts are ignored.

---

## 👩‍💻 Authors
- **Sanjna** (2412490)
- **Azeema** (2512474)

Submitted to: **Ms Misbah Anwer**
Department of Computer Science, SZABIST University
