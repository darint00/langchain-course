# Section 2

## 6. What is Langchain


* Allows you to build a application that incorporates the use of an LLM
* Langchain is a library that provides that functionality (python)

* abstracts the process of interacting with an LLM like chatgpt, claude, ollama
    - Prompting, etc.  
    - Document loaders to load other datasources. (RAG)
        * But doesn't store in a vector database??
 
## 7. What are we Building
    
* Writing the hello world langchain, send it into an LLM
* Learn by doing.
* 

## 8. Bootstrapping Environment - Langchain

    a) create a new branch and remove all files
    b) uv init
        - creates pyproject.toml, main.py .python-version
    c) uv add langchain
        - created .venv folder and updated toml file
    d) select main.py and click on top/right Play
        - it runs .venv/bin/activate
    e) uv add langchain-openai
    f) uv add python-dotenv black isort
    g) create .gitignore
        - search python github .gitignore 
        - copy/paste into .gitignore file
    h) uv add langchain-ollama
        - to use opensource models
    i)  add dotenv,os  to main.py







