# 🛠️ Developer Guide

Welcome to the development documentation for **Transversor**. This guide provides the necessary steps to set up, run, and contribute to the project in a local environment.

## 📋 Prerequisites
Before starting, ensure you have the following installed:
* **Python 3.9 or higher**: You can check your version with `python --version`.
* **Git**: To clone and manage the repository.
* **Pip**: The Python package manager.

---

## ⚙️ Local Environment Setup

Follow these steps to get the project running on your machine:

### 1. Clone the Repository
```bash
git clone [https://github.com/AlvaroEC/transversor.git](https://github.com/AlvaroEC/transversor.git)
cd transversor 
```

### 2. Create a Virtual Environment (Recommended)
It is highly recommended to use a virtual environment to avoid dependency conflicts.
```bash
# Create the environment
python -m venv venv

# Activate it:
# Windows:
.\venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate 
```

### 3. Install Dependencies
Install all required libraries using the provided requirements file:
```bash 
pip install -r requirements.txt 
```

### 🚀 Running the Application
Once the setup is complete, you can launch the Gradio interface locally:
```bash
python app.py
```

### 🧪 Testing and Troubleshooting
Missing dependencies: If you encounter an "ImportError", double-check that you have activated the virtual environment and installed the requirements.

Port Conflicts: If port 7860 is in use, Gradio will automatically try to find the next available port.

Translation Limits: Remember that for local testing, the 5,000-character limit per request still applies due to the free API constraints.

--

If you wish to contribute to the code, please refer to the [CONTRIBUTING.md](https://www.google.com/search?q=https://github.com/AlvaroEC/transversor/blob/main/CONTRIBUTING.md) file in the main repository.