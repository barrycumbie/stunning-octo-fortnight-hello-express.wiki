# Quick Guide

### Check your prereqs
1. `Node -v` (install latest LTS version from Nodejs.org, accept all std config, restart vscode) 
2. `git -v` (on a gitbash terminal) 

### On GitHub 
1. Create a new repo, select the Node.js `.gitignore` template
2. Copy the Git Clone URL

### on gitBash
1. `cd` into where you want to work (e.g. `cd Desktop`)
2. `git clone <your-copied-github-url.git>
3. `cd` into that new directory you just make (use `ls` to see what's in there
4. `code .` to open up in vsCode

### on vsCode
1. open a gitbash terminal
2. `git status` (just to check)
3. `npm init -y` => builds your `package.json`
4. `npm i express`
5. `touch app.mjs`
6. in app.mjs:

```js
import express from 'express'

const app = express()

app.get('/', (req, res) => {
  res.send('Hello World')
})

app.listen(3000)
```

> from: https://www.npmjs.com/package/express

7. `node app.mjs`
8. In g/chrome: https://localhost:3000
  * you may have to allow the firewall to launch the app. 

9. Making changes? Stop & Start your server
  * <kbd>ctrl + c</kbd> 

## 🫡 the git salute

_Saving your work (note that "salute" is a phrase I made up_

1. `git status` (never can use this too much)
1. `git add .` 
1. `git status` (🔴 to 🟢) 
1. `git commit -m 'set up'` (or your own, better commit msg)
1. `git status`
1. `git push` (first time...prompted for your GitHub credentials 


