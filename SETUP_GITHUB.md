# Push This Folder to GitHub

Use this folder as the contents of a **new public repo** under [github.com/WyrmSnack](https://github.com/WyrmSnack).

1. **Create a new repo** on GitHub named `isorythm-sample`. Do not add a README, .gitignore, or license when creating it.

2. **From this folder**, initialize git and push:
   ```bash
   cd path/to/isorythm-sample-repo
   git init
   git add README.md SETUP_GITHUB.md
   git commit -m "Add Isorythm sample overview"
   git branch -M main
   git remote add origin https://github.com/WyrmSnack/isorythm-sample.git
   git push -u origin main
   ```

3. **Optional:** Add a repo description on GitHub (e.g. “Isorythm — framework-agnostic multi-agent orchestration platform”) and pin the repo or link it from your profile.
