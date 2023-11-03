# Setup and Installation

Welcome to the setup and installation guide for the project! To ensure a seamless experience, let's walk through the required prerequisites and a step-by-step installation guide.

## Prerequisites

1. **Trackmania Nations Forever**

**Description:**  
Trackmania Nations Forever is the base game required for our project to function. It's a popular racing game that our tools and modifications build upon.

**How to Install:**  
- [Download Trackmania Nations Forever from Steam](https://store.steampowered.com/app/11020/TrackMania_Nations_Forever/).

2. **TMInterface (Version < 2.0.0)**

**Description:**  
TMInterface is a tool that provides enhanced functionality for Trackmania Nations Forever.

**How to Install:**  
- Download [TMInterface 1.4.3](https://donadigo.com/files/TMInterface/TMInterface_1.4.3_Setup.exe) (recommended version for our project).
- Follow the installation instructions on the [TMInterface website](https://donadigo.com/tminterface/installation).

3. **Python 3.10**

**Description:**  
Python is the programming language in which our project is written. The codebase is compatible with Python 3.10.

**How to Install:**  
- Download [Python 3.10](https://www.python.org/downloads/release/python-3100/).
- Ensure you check the "Add Python to PATH" option during installation. It helps in running Python commands from the terminal.

4. **PyTorch (Version 2 with Cuda 11.8)**

**Description:**  
PyTorch is an open-source machine learning library. Our project uses it for various computations and data processing tasks.

**How to Install:**  
1. Ensure you have a CUDA-compatible GPU for version 11.8.
2. Make sure you have Python installed (as described above).
3. Open your terminal or command prompt.
4. Run the following command:
`pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118`

## Step-by-Step Installation Guide

Follow the steps below to set up the project on your local machine:

1. **Clone the Repository**

Firstly, you need to clone the repository to your local machine. This will create a copy of the project's source code on your computer. This can be done by running the following command:
`git clone https://github.com/pb4git/trackmania_rl_public.git`

2. **Navigate to the Project Directory**

After cloning, navigate to the project's root directory by running the following command: `cd trackmania_rl_public`

3. **Install the Required Python Package**
The project has a list of required Python packages. These can be installed using the pip command:
`pip install -r requirements.txt`

4. **Install the Project as an Editable Package**
By installing the project as an editable package, any changes you make to the source code will immediately affect the installed package. This can be done by running the following command: `pip install -e .`




