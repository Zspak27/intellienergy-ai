# Netlify and GitHub publication
Netlify: sign in, Add new project / Deploy manually, upload the extracted project folder (or a folder containing only index.html). No build command; publish directory is the folder containing index.html. The static demo works without a gateway. For physical mode use an HTTPS gateway with matching CORS origin; browser mixed-content rules may block insecure remote endpoints. Never put device or reader secrets in the repository or frontend source.

GitHub: create a new public repository named intellienergy-ai, without initial files. From extracted folder run:
```sh
git init
git add .
git commit -m "Initial AI-assisted IntelliEnergy AI prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/intellienergy-ai.git
git push -u origin main
```
Review code and licence before publication. Add actual live URL to repository About after deployment. Publish only real test results and genuine contributions. No repository or Netlify site has been created by this package.
