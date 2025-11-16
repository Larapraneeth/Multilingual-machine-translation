✅ Project Overview

This project implements a multilingual machine translation web application using Python.
The web app lets users translate text between multiple languages via a simple interface. It aims to provide an easy-to-use translation tool powered by Python and web technologies.

🧰 Features

Translate input text from one language to another.

Supports multiple source and target languages (as defined).

Web interface (via app.py) for user-friendly interaction.

Dependencies managed via requirements.txt.

Modular code base for easy extension.

📁 Repository Structure
Multilingual-machine-translation/
│
├── app.py                # The main web application entry point  
├── requirements.txt      # Python dependencies  
├── .gitignore            # Git ignore rules  
├── templates/            # HTML templates for the web UI  
│   └── …  
└── README.md             # This documentation file  

🚀 Getting Started
Prerequisites

Python 3.x installed on your system.

pip (Python package installer).

A modern web browser (for accessing the UI).

Installation

Clone the repository:

git clone https://github.com/Larapraneeth/Multilingual-machine-translation.git
cd Multilingual-machine-translation


Create a virtual environment (optional but recommended):

python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate


Install dependencies:

pip install -r requirements.txt

Running the Application
python app.py


Then open your browser and navigate to the address printed in the console (typically http://127.0.0.1:5000/).

🛠 Usage

On the web page, enter the text you want to translate.

Select source and target languages.

Click “Translate” to view the translated output.

Optionally clear the input or adjust languages and retry.

🧱 Configuration & Customisation

Languages supported: Modify the list of languages in app.py or the configuration part if you want to add/remove languages.

Templates: You can update the HTML templates in the templates/ folder to change the UI layout, styling or add new UI components.

Backend logic: Extend app.py to hook into other translation APIs or models, add authentication, logging, or caching.
