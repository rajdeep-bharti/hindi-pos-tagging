# Part-of-Speech Tagging for Hindi

NLP coursework project comparing three methods for part-of-speech (POS) tagging of Hindi, a morphologically rich Indian language.

## Problem
POS tagging labels each word in a sentence (noun, verb, adjective and so on) and is a basic building block for language technology. Hindi is harder than English because word forms change a lot.

## Data
- UD Hindi HDTB dataset, official train/test splits
- Train: 13,306 sentences / 281,057 tokens
- Test: 1,684 sentences / 35,430 tokens

## Approach
- Compared three approaches: HMM, CRF and BiLSTM
- Measured overall accuracy, macro-F1 and accuracy on unknown words
- Analysed where each method fails, especially on words never seen in training

## Key results
- CRF: best accuracy at 95.98%, macro-F1 91.25%
- BiLSTM: 94.75% accuracy, macro-F1 91.33%
- HMM: 92.45% accuracy, macro-F1 85.04%
- Unknown-word accuracy: CRF 76.85%, BiLSTM 58.95%, HMM 36.12%

## Tools
Python, natural language processing coursework concepts

## What I learned
Why feature-based methods can beat a basic neural model on limited data, and how to evaluate language models beyond a single accuracy number.

---
*Academic project by Rajdeep Bharti, M.Sc. Data Science, Chandigarh University.*
