# Plagiarism Detection

This is a small Java desktop app that compares two pieces of text and tells you how similar they are. You paste the original text on the left, the suspected text on the right, press a button, and it gives you a percentage and a verdict.

We made it for our Finite Automata Theory and Formal Language course at SZABIST. The report and slides we submitted are in the `docs` folder.

## What it does

- Takes two texts as input
- Shows the similarity percentage, matched words, total words and unique words
- Gives a verdict in red, yellow or green depending on the score
- Has a simple animated bar showing the match ratio
- Warns you if one of the boxes is empty
- Has a clear button to start over

## How it works

Both texts are made lowercase and split into words (anything that isn't a letter counts as a separator). Then each word from the original text is looked up in the suspected text. The score is:

```
similarity = matched words / total words in original text * 100
```

| Score | Verdict |
|-------|---------|
| 70% or more | High plagiarism |
| 40% to 69% | Moderate similarity |
| Below 40% | Low similarity |

## Running it

You need Java (JDK 8 or newer) installed. You can check with `java -version`.

```bash
git clone https://github.com/YOUR-USERNAME/plagiarism-detection.git
cd plagiarism-detection
javac PlagiarismDetector.java
java PlagiarismDetector
```

A window will open. Paste your texts, click **RUN ANALYSIS**, and use **CLEAR ALL** when you want to reset.

## Files

```
PlagiarismDetector.java   - the whole app (GUI and logic)
docs/                     - project report and presentation
README.md
```

## Built with

Java, Swing for the interface, and a `HashSet` plus regex for the word matching.

## Known limitations

- It only compares single words, so it won't catch copied sentence structure or reworded text.
- The score is one-directional: it measures how much of the original appears in the suspected text, not the other way round.
- Only English letters are counted, so numbers and other languages are ignored.

## Authors

Sanjna (2412490) and Azeema (2512474)
Submitted to Ms Misbah Anwer, Department of Computer Science, SZABIST University
