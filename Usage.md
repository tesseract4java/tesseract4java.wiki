## Overview

The main view is divided into three sections:

 1. Pages
 2. Training files
 3. Working page, which itself consists of various steps:
     1. Pre-processing
     2. Box Editor
     3. Symbol Overview
     4. Recognition
     5. Evaluation

The working pane will show the page, which is selected in the pages list applied to the selected training file.

## Getting started

### Important settings

Before you can start creating new projects, you have to set the environment variable `TESSDATA_PREFIX`, which points at
the directory that contains your "tessdata" directory. Usually this environment variable is set when you install
Tesseract.

### Creating a new project

File &rarr; New Project will ask you for a directory where your images are located. You can also check which kinds of
images you want to look for. Once you create the new project, a directory called "tesseract-project" is created in the
selected directory where all project-relevant data is stored.

## Pre-processing

The pre-processing step currently supports binarization of non-black-and-white images. You can play with the parameters
and update the image by clicking the "Preview" button. Once you are happy with the results, you can click "Apply to all
pages". Single pages can then be optimized by finding other parameters that work better and clicking "Apply to current
page".