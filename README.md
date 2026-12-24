# Ai-agenAI Research Agent
One CrewAI agent that searches DuckDuckGo and writes a cited report using
openai/gpt-oss-120b on Groq. No local installation needed.

How it works
You enter a topic in Streamlit.
The agent runs up to 2 DuckDuckGo searches (5 results each).
It writes a report from the result titles and snippets (it does not open full pages).
The app appends the source URLs itself, so the links are not invented by the model.
Step 1: Create a Groq API key
Go to https://console.groq.com and sign up.
Open API Keys > Create API Key.
Copy the key now (it starts with gsk_). Never put it in a file on GitHub.
Step 2: Upload to GitHub
Sign in at https://github.com and click New repository.
Name it ai-research-agent and click Create repository.
Click uploading an existing file, add app.py, requirements.txt
and README.md, then Commit changes.
Click Add file > Create new file, type .streamlit/config.toml
as the name (the / creates the folder), paste the contents, and commit.
Repeat for .gitignore.
All files must be at the top level of the repository, not inside an extra folder.

Step 3: Deploy on Streamlit Community Cloud
Go to https://share.streamlit.io and sign in with GitHub.

Click Create app and choose to deploy from GitHub.

Select your repository, branch main, main file app.py.

Open Advanced settings, choose Python 3.12, and paste into Secrets:

GROQ_API_KEY = "gsk_your_real_key"
Click Deploy. The first build can take several minutes.

To change the key later: your app > Settings > Secrets.

Step 4: Use it
Enter a topic, click Generate report, then Download report (Markdown file).

Troubleshooting
Problem	Fix
Missing key error	Check the secret is named GROQ_API_KEY and has quotes
401 error	Create a new Groq key and update Secrets
429 / rate limit	Wait a minute. The free tier has per-minute and daily token limits
No sources	DuckDuckGo may be throttling the shared server; retry later
Install fails	Confirm Python 3.12 (delete and redeploy the app to change it), then read the logs
Anyone who can open your app uses your Groq quota, so share the link with care.

Getting help from Claude
Paste app.py and the full error from Manage app (logs) into Claude and ask
for a fix. Remove any API keys before pasting.t
