# GitHub repository details

Display name: **SMS Spam Detection with TF-IDF**

Repository name: `tfidf-sms-spam-classification`

Description (paste in About):

A browser-based SMS spam-classification lab using TF-IDF and Naive Bayes, with token explanations and evaluation after message deduplication.

Topics (enter separately):

`natural-language-processing spam-classification sms-classification tf-idf naive-bayes scikit-learn javascript`

Website: paste your actual Vercel deployment URL after deploying. A suggested slug is not a reserved or deployed domain.

In About, keep Deployments enabled. Show Releases or Packages only if you use those features.

## Rename after pushing

In the existing GitHub repository, open Settings → General → Repository name. Enter `tfidf-sms-spam-classification` and choose Rename. Then, inside your local Git clone:

```powershell
git remote set-url origin https://github.com/SOLANKYYY/tfidf-sms-spam-classification.git
python scripts/update_repo_links.py tfidf-sms-spam-classification
python scripts/build_standalone.py
git add .
git commit -m "Update repository links after rename"
git push
```

Update the connected repository in Vercel if necessary and check the live Source link. This package has not changed your remote repository.
