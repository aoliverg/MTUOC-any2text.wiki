## Introduction

This set of scripts and programs can convert files in several formats to text files. It uses the library [textract](https://textract.readthedocs.io/en/stable/). Refer to its documentation for the list of available file formats. MTUOC-any2text is offered in several different versions:

* To transform a single file or all the files in a given directory.
* To use in the terminal or with a Graphical User Interface (GUI).

The combination of these two conditions gives 4 versions of the program:

* MTUOC-any2text.py: converts a single file using the terminal.
* MTUOC-any2textGUI: converts a single file using the Graphical User Interface (GUI).
* MTUOC-any2textDIR.py: converts all files in a directory using the terminal.
* MTUOC-any2textDIRGUI.py: converts all files in a directory using the Graphical User Interface (GUI).

**Prerequisites**

The prerequisites are given in the requirements.txt file. To install them use:

```pip install install -r requirements.txt```

or ```pip3``` depending on your installation.

## MTUOC-any2text.py

This program convert a single file using the terminal. You can use the option -h to get the help of the program:

```
python3 MTUOC-any2text.py -h
usage: MTUOC-any2text.py [-h] -i INPUTFILE [-f]

MTUOC-any2text: A script to convert several file formats to text using textract. See available file
formats and requirements at: https://textract.readthedocs.io/en/stable/

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTFILE, --input INPUTFILE
                        The input file to convert.
  -f, --fixpdf          Fix some issues in PDF conversion.
```

To convert the docx file named file.docx you can write:

```python3 MTUOC-any2text.py -i file.docx```

The converted text file will be named file.docx.txt

When converting PDF files, you can use the -f option to try to fix the incorrect line breaks in the document. It uses a simple heuristic so it is advisable to convert without the -f option and check the results, and if incorrect line breaks appear, then use the -f option and check if the conversion is better.


