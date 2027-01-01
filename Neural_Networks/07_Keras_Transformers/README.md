# Implementing A Tansformer using a Sequence to Sequence architecture with self attention For Language Translation using keras

## Overview

This experiment investigates how to build, train and evaluate a transformer network for language translation.
- Input Language: English
- Output Language: Spanish

## Implementation

### Requirements

- tensorflow
- matplotlib
-contourpy (check if it is pre-installed)

### Methodollogy

__1. Prepare Input / Output Synthetic Data.__

**STEP 1:** We start by definging the input and output sequences.

**STEP 2:** For each sequence / sentence in the output set, we prepend ```"startseq "``` and append ```" endseq"```. This helps the decoder where to start and end translation.

**STEP 3:** Tokenization & Vocabulary creation
This step converts the words into numerical sequences, and we create a ```Vocabulary``` for Input Language and Output Language.

**STEP 4:** Add Padding to all sequences to ensure all are of same length.

## Observation

- contourpy : ContourPy is a Python library for calculating contours of 2D quadrilateral grids. It is written in C++11 and wrapped using pybind11.
Link to documentation: https://pypi.org/project/contourpy/
