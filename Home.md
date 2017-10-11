# Quick start

## Prerequisites

- [Node.js](https://nodejs.org/en/) (v6 or higher)
- [Git Client](https://git-scm.com/) - version control, optional, but highly recommended
- [Yeoman](http://yeoman.io/) - scaffolding engine
- [TypeScript](https://www.typescriptlang.org/) - surepset of JavaScript
- [Webpack](https://webpack.github.io/) - build/bundling tool
- [Gulp](https://gulpjs.com/) - tasks manager
- [TSLint](https://palantir.github.io/tslint/) - code style analysis
- [Yarn](https://yarnpkg.com/en/) - alternative package manager client, optional
- [generator-sppp](https://github.com/koltyakov/generator-sppp) - SharePoint front-ent projects generator

### Install Node.js

Check installation:

```bash
node -v
```
```bash
npm -v
```

Should return versions numbers.

### Install global dependencies

```bash
npm i yo generator-sppp typescript tslint yarn webpack gulp -g
```

## Project creation

In a console:

1\. Create a project folder

2\. Navigate to the folder

```bash
mkdir my-project && cd my-project
```

3\. Init git [optional]

```bash
git init
```

4\. Run generator

```bash
yo sppp
```

5\. Follow generator wizard instructions

Project scaffolders should be created, all necessary dependencies installed.

6\. Init connection with SharePoint

```bash
gulp config
```

Follow auth wizard prompts. [More about auth options](https://github.com/s-KaiNet/node-sp-auth/wiki).

Supports SharePoint 2016, 2013, SPO.

7\. Run watch task

```bash
gulp watch
```

The task watches for changes and uploads to SharePoint.

8\. Can start development now

## Development parts

### Scripts

`./src/scripts` TypeScript and ES6 can be written here.
The default entry script is `./src/scripts/index.ts`. [Can be redefined].

### Styles

`./src/styles` SASS (.scss) can be written here.
The default entry style is `./src/styles/index.scss`. [Can be redefined].

### Webparts

`./src/webparts` CEWP in [.hbs](http://handlebarsjs.com/) (compiled to .html) format can be written here.

### Masterpages

`./src/masterpage` MasterPage in [.hbs](http://handlebarsjs.com/) (compiled to .html) fromat can be developed here.

### Layouts

`./src/masterpage/layouts` publishing pages layouts in [.hbs](http://handlebarsjs.com/) (compiled to .html) fromat can be developed here.

## Build configuration

A variety of options can be configured in `./config/app.json`. [See more](https://github.com/koltyakov/sp-build-tasks/wiki/Build-options) settigns.

## Build tasks

[List of tasks](https://github.com/koltyakov/sp-build-tasks/wiki/Tasks).

Popular tasks:

### Compile sources to distribution files

```bash
gulp build
```

### Publish distribution files to SharePoint

```bash
gulp push
```

### Dev mode watching assets

```bash
gulp watch
```

## Questions

1\. Rise an issue in related projects or

2\. Join the [chat on Gitter](https://gitter.im/sharepoint-node/Lobby)