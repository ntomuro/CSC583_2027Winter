# :school_satchel: CSC583 NLP (Winter 2027)

Code and file repository for assignments and project.

## :books: Assignments

The assignments are added here during the quarter.  Available so far:

- Homework #0: :robot: (Quiz) Python regular expressions, linguistic essentials
- Homework #1: :alien: Cleaning Text with Regular Expressions; Words vs. Subword (LLM) Tokens

There will also be a **Final Project** due at the end of the course.

## :computer: Lecture code

The folder **code** has notebooks used in the lectures:

- Regex_review.ipynb -- regular expressions in Python, for self-study (lecture 03)
- regex_class_demo.ipynb -- the in-class regex demo (lecture 03), with its input file nlp_preprocessing_example.txt
- PyTorch_intro.ipynb -- PyTorch for students who know Keras: tensors, gradients, the training loop, inference (optional; Section 6.1 also needs TensorFlow, which Colab has)

## :wrench: Development platforms

Homework is done in a Python notebook (`.ipynb`).  You can work on **Google Colab** or on **your own machine**.
No homework needs a GPU, but training in HW5 is faster with one.  The default final project needs a GPU (e.g., a T4 on Colab).

### Option 1: Google Colab (nothing to install)

1. Go to <https://colab.research.google.com> and sign in with a Google account.
2. **File > New notebook**.  (To open a notebook from this repository, see the steps under **Note** below.)
3. Colab already has most libraries.  If an assignment page says to install one, run it in the first cell,
   e.g. `!pip install gensim` for HW2.
4. Read data files straight from this repository with their "raw" URL (each assignment page shows the code),
   or upload them with the folder icon on the left.

Colab deletes your files when the session ends.  Download your notebook (**File > Download > Download .ipynb**)
or save it to Google Drive (**File > Save a copy in Drive**) before you close it.

### Option 2: your own machine (Windows)

#### Step 1. Install Python 3.12 (once)

Download the installer from <https://www.python.org/downloads/>.  On its first screen, tick
**"Add python.exe to PATH"**.  Check in a new PowerShell window: `py -3.12 --version`.
(Do not use the "python" that opens the Microsoft Store.)

The course files were tested with Python 3.12; 3.10 and 3.11 should also work.  If you already have a newer Python, install 3.12 next to it and use 3.12 for this course.

#### Step 2a. With VS Code (recommended)

1. Install VS Code from <https://code.visualstudio.com>, then, in its **Extensions** view, install
   **Python** and **Jupyter** (both by Microsoft).
2. Make a folder for the course, and open it with **File > Open Folder**.  Put the assignment's
   `requirements.txt` in it.
3. Open the Command Palette (**Ctrl+Shift+P**), run **Python: Create Environment**,
   choose **Venv**, then Python 3.12, and tick `requirements.txt` when it asks which dependencies to install.
   VS Code makes a `.venv` folder and installs the libraries (this takes a few minutes for HW2).
4. Make a notebook with **File > New File > Jupyter Notebook**.  Click **Select Kernel** (top right) and choose
   `.venv`.  Run a cell with **Shift+Enter**.

For a later assignment, open a terminal in VS Code (**Terminal > New Terminal**; it activates `.venv` for you)
and run `pip install -r requirements.txt` with that assignment's file.

#### Step 2b. Without VS Code (terminal and Jupyter)

In the course folder, make a virtual environment, so the course libraries do not mix with others:

| | PowerShell |
|---|---|
| create (once) | `py -3.12 -m venv .venv` |
| activate (each time) | `.venv\Scripts\Activate.ps1` |
| install | `pip install -r requirements.txt` |
| open notebooks | `jupyter notebook` |

If PowerShell refuses to run the activate script, run once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

#### Notes

- Each homework folder (`HW1`, `HW2`, ...) has its own `requirements.txt`.  Install them all into the same
  environment as the course goes on.  (HW3 has none: it needs nothing beyond HW1 or HW2.)
- **MacBook**: the steps are the same, but in Terminal use `python3 -m venv .venv` and `source .venv/bin/activate`.
  For the final project, use Google Colab.
- On Linux without a GPU, follow the note at the top of HW2's `requirements.txt` (it avoids a 2 GB download).
- The first run of some assignments downloads models and data (HW2: about 1 GB).  Leave a few GB of disk space.

### In your write-up

Each write-up starts with your environment: the platform (Colab, or your OS), the IDE (Colab, VS Code,
Jupyter, ...) and the main libraries with their versions.  To list the versions, run:

```python
import sys, importlib.metadata as md
print(sys.version)
for lib in ["nltk", "transformers", "matplotlib"]:      # add the libraries the assignment uses
    print(lib, md.version(lib))
```

## :rocket: Note

Partial code files are provided for some assignments.  They are jupyter notebook files and were tested to run on Google Colab.  You are encouraged to use the platform.

:smiley: To copy a Jupyter notebook from this repository and use it in Google Colab, follow these steps:

1. Find the .ipynb file in the GitHub repo.
2. Click on the file to view its contents.
3. Copy the URL of the notebook from your browser.
4. Go to Google Colab.
5. Click File -> Open notebook -> GitHub tab.
6. Paste the GitHub URL into the search bar.
7. Click Open to launch the notebook in Colab.
