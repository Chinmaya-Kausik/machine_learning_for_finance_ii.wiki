In Lab 1, we will cover Python Basics, NumPy, Matplotlib, Pandas. To be ready for the first lab, please ensure you have the following tools installed. Due to the short notice, we will take some time at the beginning of the lab to make sure that everyone gets these tools going. This page has the links and quick instructions to set up your environment.

### 1. Install Visual Studio Code (VS Code)
- Strongly recommended if you are not already committed to an IDE.
- [Download VS Code](https://code.visualstudio.com/)
- Follow the installation instructions for your operating system.

### 2. Install Miniconda (for Python environments)
- Recommended unless you already have a version management system.
- [Download Miniconda](https://docs.conda.io/en/latest/miniconda.html) (choose the **Python 3.11** version)

### 3. Install VS Code Extensions
Once VS Code is installed, add these extensions:
- [Python Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- [Jupyter Extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

### 4. Create a Conda Environment and Install Packages
After installing Miniconda:
1. Open a terminal (or Anaconda Prompt) and run:
   ```bash
   conda create --name ml_finance python=3.11
   conda activate ml_finance
   pip install yfinance
   conda install numpy pandas matplotlib jupyter
2. If you are using a different version control system, make sure you have all these packages.
