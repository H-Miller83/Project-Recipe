# Project-Recipe


## 1. Create GitHub Repo

To start off your new project, first go to GitHub and create a new repository that will store all your files.

## 2. Create a Codespace

Within the new repo, hit the green "Code" button, go to "Codespaces," and create a new codespace.

This will automatically open VS code on your browser, but if you want to open the codespace in the application:

- Open a new window on VS code
- Click on "connnect to"
- Click "connect to Codespace"
- Select the GitHub repo with the active codespace that you want to work on

## 3. Install Extensions

Install **Jupyer** notebook into your codespace so you can create an executable python script with code breaks.

If you're working with data, you should install **Data Wrangler** to better understand and interpret whatever data you're using.

## 4. Virtual Environment

In your terminal, create and activate a virtual environment that will be used for project work.

- Command (in bash) for creating virtual environment: python -m venv .venv 
- Command (in bash) for activating virtual environment: source .venv/bin/activate

## 5. Gitignore File

Create a .gitignore file in your project folder and make sure to include .venv in there so git can ignore all the files that you intall in your virtual environment.

## 6. Create Requirements File

Before working, create a requirement.txt file by clicking the new file icon on the left where you files/folders will be. 

As you go along your project, once you install external libraries you will need to add them to this requirements file using pip freeze. 

For example, if you wanted plotly:

- In your terminal: run pip install pandas
- Then run: pip freeze > requirements.txt

This will add all newly installed packages into the text file. 




