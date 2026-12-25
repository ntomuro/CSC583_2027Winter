# :alien: HW#1  Cleaning Text with Regular Expressions; Words vs. Subword (LLM) Tokens

Assignment page: https://condor.depaul.edu/ntomuro/courses/583/2027winter/assign/HW1/hw1-2027winter.html

### :robot: Repository of the data files of the assignment.
<ul>
  <li>data/sherlock-adventures.txt -- <i>The Adventures of Sherlock Holmes</i> (text A), exactly as downloaded from Project Gutenberg</li>
  <li>data/sherlock-memoirs.txt -- <i>The Memoirs of Sherlock Holmes</i> (text B), exactly as downloaded from Project Gutenberg</li>
</ul>

Read the files directly from GitHub, as shown on the assignment page:

    from urllib.request import urlopen
    url = "https://raw.githubusercontent.com/ntomuro/CSC583_2027Winter/main/HW1/data/sherlock-adventures.txt"
    raw = urlopen(url).read().decode("utf-8")

On your own machine, install the libraries with `pip install -r requirements.txt` (the file is in this folder; see **Development platforms** in the main README).  Google Colab already has them.

Start-up code: **583_hw1_startup2027.ipynb** (in this folder) has the library setup and the overall flow of the homework; write your code in the cells marked "Write your code".

The data files are unchanged on purpose (license header and footer, table of contents, curly quotes, Windows line ends): cleaning them is part of Task 1.

## Acknowledgments

Maintained by Noriko Tomuro
