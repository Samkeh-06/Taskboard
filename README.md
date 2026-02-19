#Taskboard-Toolchain and Evidence Pack

##Node.js & npm Verification
Node.js version: v24.13.1
npm version: 11.8.0

##hello-node.js Output
Executing 'node hello-node.js' produces:
{name: Setup Taskboard, 
status:'Complete',
environment: 'Node.js working'
}

##Git initialization & commit
1. Git repository initialized: git init
2. Initial commit made: "evidence:verify node installation and add hello-node script and baseline HTML"

##Browser & Network panel
-Opened index.html in Chrome - web page loaded successfully
-Network panel show index.html document request with status 304.

##Purpose
This README document the setup of the development environment(Git,Node.js) and verifies that the environment is fuctional and reproducible. It provides evidence for the assessment requirements.

## Evidence Screenshots

### Node.js & npm Verification
![Node Version](screenshots/node-version.png)

### hello-node.js Output
![Hello Node Output](screenshots/hello-node.png)

### Chrome Network Panel
![Network Panel](screenshots/network-panel.png)

### TaskBoard Pages
![Index Page](screenshots/home-page.png)
![Add Task Page](screenshots/add-task-page.png)
![About Page](screenshots/about-page.png)


##Semantic HTML & Accessibility Decision
1. **Semantic structure:** Used <header>,<nav>,<main>,<section>,and <footer> to provide clear meaning and heirarchy.
2. **Skip to content:** Added a "skip to content" link at the top for screen readers and keyboard users.