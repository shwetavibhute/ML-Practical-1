# Practical 1 Submission Template
## Machine Learning Course - 316316
## Installation of IDE with Necessary Libraries

---

## 📝 STUDENT DETAILS

**Name:** Shweta laxmikant vibhute

**Roll Number:** 2026CS019

**Date of Submission:** 13/07/2026

**Practical Number:** 1

**IDE Used:** ☐ Jupyter   ☐ Anaconda   ☑ VS Code   ☐ Google Colab   ☐ PyCharm   ☐ Other 

---

## 📋 PRACTICAL OVERVIEW

**Practical Title:** Installation of IDE with Necessary Libraries

**Duration:** 2 Hours

**Course Code:** 316316 - Machine Learning

**Semester:** 6th

---

## ✅ LEARNING OUTCOMES VERIFICATION

Check off each learning outcome you have completed:

- [ ] **LO1:** Installed and configured Python 3.9+ on system

- [ ] **LO2:** Created and activated virtual environment successfully

- [ ] **LO3:** Installed all required ML libraries (NumPy, Pandas, Matplotlib, Scikit-learn)

- [ ] **LO4:** Set up and tested Jupyter Notebook environment

- [ ] **LO5:** Verified all installations with import statements

- [ ] **LO6:** Created requirements.txt file with all 
dependencies

- [ ] **LO7:** Executed basic Python test programs


- [ ] **LO8:** Resolved any installation issues encountered

---
## 💻 SYSTEM INFORMATION

**Operating System:** Windows

**OS Version:** Windows 11 Pro Version 25H2 (OS Build 26200.8737)

**System Architecture:** 64-bit

**RAM Available:** 8 GB

**Disk Space Available:** 13.6 GB

---

## 🐍 PYTHON INSTALLATION DETAILS

**Python Version:** Python 3.14.6

**Installation Path:** C:\Users\Admin\AppData\Local\Programs\Python\Python314

 **Python Executable:** C:\Users\Admin\AppData\Local\Programs\Python\Python314\python.exe

**pip Version:** pip 26.1.2 

---
## 📦 LIBRARY INSTALLATION VERIFICATION

### Required Libraries Status:

| Library | Version | Status | Installation Command |
|---------|---------|--------|---------------------|
| numpy | 2.5.1 | ☑ Installed | `pip install numpy` |
| pandas | 3.0.3 | ☑ Installed | `pip install pandas` |
| matplotlib | 3.11.0 | ☑ Installed | `pip install matplotlib` |
| scikit-learn | 1.9.0 | ☑ Installed | `pip install scikit-learn` |
| scipy | 1.16.0 | ☑ Installed | `pip install scipy` |
| jupyter | Installed | ☑ Installed | `pip install jupyter` |

**Total Libraries Successfully Installed:** **6 / 6**

---

## 🏠 VIRTUAL ENVIRONMENT DETAILS

**Virtual Environment Name:** ml_env

**Virtual Environment Path:** G:\Intership\ML practical1\ml_env

**Activation Command:** ml_env\Scripts\activate

**Deactivation Command:** deactivate

---

## 📊 INSTALLATION EVALUATION LOG

### Step-by-Step Installation Process:

1. **Python Installation:**
   - Command used:
     ```bash
     python --version
     ```
   - Output: Python 3.14.6 installed successfully.
   - Status: ☑ Success

2. **Virtual Environment Creation:**
   - Command used:
     ```bash
     py -m venv ml_env
     ```
   - Output: Virtual environment created successfully.
   - Status: ☑ Success

3. **Library Installation (NumPy):**
   - Command used:
     ```bash
     py -m pip install numpy
     ```
   - Output: Successfully installed NumPy.
   - Status: ☑ Success

4. **Library Installation (Pandas):**
   - Command used:
     ```bash
     py -m pip install pandas
     ```
   - Output: Successfully installed Pandas.
   - Status: ☑ Success

5. **Library Installation (Matplotlib):**
   - Command used:
     ```bash
     py -m pip install matplotlib
     ```
   - Output: Successfully installed Matplotlib.
   - Status: ☑ Success

6. **Library Installation (Scikit-learn):**
   - Command used:
     ```bash
     py -m pip install scikit-learn
     ```
   - Output: Successfully installed Scikit-learn.
   - Status: ☑ Success

7. **Jupyter Notebook Setup:**
   - Command used:
     ```bash
     py -m pip install jupyter
     ```
   - Output: Jupyter Notebook installed successfully.
   - Status: ☑ Success

---
## 🧪 VERIFICATION TEST RESULTS

### Test 1: Python Version Check

**Command:**
```bash
python --version
```

**Output:**
```text
Python 3.14.6
```

**Result:** ☑ PASSED

---

### Test 2: Library Import Test

**Command:**
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

print("All imports successful")
```

**Output:**
```text
All imports successful
```

**Result:** ☑ PASSED

---

### Test 3: Basic Functionality Test

**Command:**
```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])

print("NumPy array:", arr)
print("Mean:", np.mean(arr))
```

**Output:**
```text
NumPy array: [1 2 3 4 5]
Mean: 3.0
```

**Result:** ☑ PASSED

---

### Test 4: Jupyter Notebook Test

**Command:**
```bash
jupyter notebook
```

**Output:**
```text
Jupyter Notebook launched successfully.
```

**Result:** ☑ PASSED
**Output:**
```text
All imports successful
```

**Result:** ☑ PASSED

---

### Test 3: Basic Functionality Test

**Command:**
```python
import numpy as np
arr = np.array([1, 2, 3, 4, 5])
print("NumPy array:", arr)
print("Mean:", np.mean(arr))
```

**Output:**
```text
NumPy array: [1 2 3 4 5]
Mean: 3.0
```

**Result:** ☑ PASSED

---

### Test 4: Jupyter Notebook Test

**Command:** `jupyter notebook`

**Output:**
```text
Jupyter Notebook launched successfully.
```

**Result:** ☑ PASSED

---

## 📄 REQUIREMENTS.TXT CONTENT

Paste the contents of your `requirements.txt` file:

```text
numpy==2.5.1
pandas==3.0.3
matplotlib==3.11.0
scikit-learn==1.9.0
scipy==1.16.0
seaborn==0.13.2
jupyter==1.1.1
```

---

## 🚨 ISSUES ENCOUNTERED & SOLUTIONS

**Issue 1:**

- Description: `ModuleNotFoundError: No module named 'sklearn'`
- Solution: Installed Scikit-learn using:

```bash
py -m pip install scikit-learn
```

**Issue 2:**

- Description: `ModuleNotFoundError: No module named 'seaborn'`
- Solution: Installed Seaborn using:

```bash
py -m pip install seaborn
```

---

## 📈 FINAL EVALUATION

**Overall Installation Status:** ☑ Complete Success

**Time Taken:** 2 Hours

**Difficulty Level:** ☑ Medium

**Additional Comments:** Successfully installed and verified Python, Jupyter Notebook, NumPy, Pandas, Matplotlib, Scikit-learn, SciPy, and Seaborn. All verification tests passed successfully.

---

## ✍️ DECLARATION

I have completed this practical independently and understand the concepts covered.

**Student Signature:** Shweta

**Date:** 13/07/2026

**Faculty Signature:** _________________________

**Date:** ______________________________
