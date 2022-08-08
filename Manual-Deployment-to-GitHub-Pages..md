# Manual Deployment to GitHub Pages.
https://learnvue.co/2020/09/how-to-deploy-your-vue-app-to-github-pages/
```
npm run build
```
```
git add dist -f
```
```
git commit -m "deploy"
```
```
git subtree push --prefix dist origin gh-pages
```
Reset dist if it shows there is nothing to commit.
```
git rm --cached dist -f
```
