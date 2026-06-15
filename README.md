# ai-education-tools

Simple Streamlit app to generate autism-friendly learning materials using OpenAI.

Run locally
```
python3 -m pip install -r requirements.txt
streamlit run .streamlit/main_app.py
```

Or use the root wrapper:
```
streamlit run main_app.py
```

Deploy to Streamlit Cloud
1. Push this repo to GitHub (make sure `main` branch exists).
2. Go to https://streamlit.io/cloud and create a new app.
3. Set the main file to `main_app.py` (or `.streamlit/main_app.py`) and add the secret `OPENAI_API_KEY` in settings.
4. Deploy and open the provided URL.

Notes
- The app expects an OpenAI API key in `st.secrets["OPENAI_API_KEY"]`.
- If pushing fails, ensure your branch is `main` (or create/push `master`), and authenticate with GitHub.
