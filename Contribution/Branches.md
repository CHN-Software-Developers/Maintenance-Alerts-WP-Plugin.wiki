# Branches introduction

## **Main branches**

In this project have **3** main branches.

1. **main**<br>
This is the branch where all of the project content exists. The content of the other branches are merge into this branch via pull requests.

2. **Auto-build**<br>
Once any modification happens to the main branch the 'Auto-build-plugin' github action gets the code from the main branch, builds the project automatically and pulls it to this branch.

3. **core-dev**<br>
This is the branch where all of the documentation, the project build programs and the documentation assets are created.

## **Other branches**

If you create a new branch this branch should be in the following standards.

1. **Developing a new feature**<br>
If you developing a new feature then, you need a new branch. The name of this branch should be like this,
> <pre>feature/[feature name]<br>feature/[version]/[feature name]</pre>
e.g.:
feature/text-color-change<br>
feature/v1.1.4/text-color-change

2. **bug fix**<br>
To release a fix for an issue you needs a branch. The name of this should be, 

> <pre>fix/[issue number]<br>fix/[version]/[issue number]</pre>
e.g.:
fix/52623<br>
fix/v1.1.4/52623

3. **New theme compatibility information**<br>
This plugin has a feature to generate a compatibility report with the theme used for the website. To update information for this compatibility checker you should create a branch like this, 

> <pre>theme-comp-info/[theme name]</pre>
e.g.:
theme-comp-info/Astra

<hr>

**Next**<br>

> [Build and test](https://github.com/Himashana/Maintenance-Alerts-WP-Plugin/wiki/Build-and-test)