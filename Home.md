# Adding a New Project to cirdles.org

In order to add a new project to the CIRDLES website, a strict set of guidelines must be followed to ensure that your new page will display. This set of instructions is assuming that you have already downloaded the **CIRDLES/cirdles.github.com** repository to your computer.

1. Navigate to the *_data* folder and then navigate to the *main-menu.yml* file.
2. Within the *main-menu.yml* file, the pages of the website are listed in groups. Go to the group titled *Projects* as shown below and add your project.
```sh
-- Projects
 - ET_Redux
 - Topsoil
 - CHRONI
 - Tripoli
 - Commons
 - MARS
 - Squid
 - Ambapo
 - McLean Regression
 - Sample
```
3. go to projects/ and add project folder. Then, add an index.html file located at projects/your_project/index.html. Within the index.html file, please add:
```sh
---
layout: default
nav-category: projects
title: Your_project
permalink: /projects/your_project/

category-order:
- - repository
- - welcome
---

{% assign items = site.your_project %}

{% include help.html %}
```
The structure of the code above allows for the link to the project's location to be created and for it to be recognized as a project. Also, the items under "category order," namely "repository" and "welcome" allow for the titles of the sections on your project page to be created like this.

![Sample Screenshot](https://github.com/CIRDLES/cirdles.github.com/blob/master/assets/images/SamplePage.png)

4. Navigate to the _config.yml and add your_project under "collections."
```sh
collections:
- chroni
- commons
- et_redux
- topsoil
- tripoli
- squid
- ambapo
- mars
- McLeanRegression
- your_project
```
5. Now, you get to create the actual project folder itself. Navigate to cirdles.github.com directory on your local machine and create your_project folder, like so: cirdles.github.com/your_project. Then, within that directory create your repository.md file to start like so: cirdles.github.com/your_project/repository.md. The 'md' means that the file is in Markdown, but if you enter code in the file that is HTML and markdown, there should be no errors. The point of this particular file is to build a section of the project page that has a link to its repository on github.com/CIRDLES. Your code for your repository.md file should look like this:
```sh
---
layout: project-page
help: your_project
title: <img src="/assets/icons/github-icon-white.png" alt="Ocotcat" height="30" width="30"> Your_project Repository
category: Repository
reference: repository
---

<a href="https://github.com/CIRDLES/your_project_repository" target="_blank">
<img src="/assets/icons/your_project_icon.png" alt="link to your_project repository" height="80" width="80">
</a>

[*If you have ideas about how to improve the help, report them here!*](https://github.com/CIRDLES/your_project/issues/new)
```