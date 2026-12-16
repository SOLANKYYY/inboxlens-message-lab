# Start with SMS Spam Detection

1. Open `OPEN-tfidf-sms-spam-classification.html`, or run `python -m http.server 8000` and visit http://localhost:8000/docs/ .
2. Read README.md, DATASET.md and REPOSITORY-DETAILS.md.
3. Upload from a fresh Git clone with the commands below. They preserve repository history and the original root-level code.

Assumes the extracted archive is at `C:\Users\omnso\Downloads\Five-Project-Showcases`:

```powershell
cd "$env:USERPROFILE\Downloads"
git clone https://github.com/SOLANKYYY/tfidf-sms-spam-classification.git SMS Spam Detection-GitHub
if ($LASTEXITCODE -ne 0) { throw "Clone failed; stop here." }
cd SMS Spam Detection-GitHub
Copy-Item "$env:USERPROFILE\Downloads\Five-Project-Showcases\SMS Spam Detection\*" . -Recurse -Force
git add .
git diff --cached --stat
git commit -m "Add SMS Spam Detection interactive showcase and research documentation"
git push
```

If `SMS Spam Detection-GitHub` already exists, use a different new folder name. If a Git command fails, stop and resolve that error before continuing. Do not force-push.

Rename only after the first successful push; see REPOSITORY-DETAILS.md. Then deploy using DEPLOYMENT.md.
