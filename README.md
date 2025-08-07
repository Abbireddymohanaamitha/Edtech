//venv is not present
pen the project with environment and path
powershell 
py -3.10 -m venv venv

open command promt 
.\venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
uvicorn api:app --reload

open anther cmd 
streamlit run str.py

//venv is present then
open the project with environment and path
powershell 
py -3.10 -m venv venv

open command promt 
.\venv\Scripts\activate
uvicorn api:app --reload

open anther cmd 
streamlit run str.py
