# Requirements
## Dependencies
* nodejs & npm (`sudo apt-get install nodejs npm`)
* bower (`sudo npm install -g bower`)

# Installation
1. Ensure that bootstrap, font-awesome and other project-specific front-end dependencies are installed:
`bower install bootstrap fontawesome` 

1. Install the recommended gulp tasks:
`npm install <GULP TASK 1> <GULP TASK 2> --save-dev`

1. Setup your gulpfile:
``

1. Setup default file structure:

```
layout/
layout_inc/head-script.php
layout_inc/header.php
layout_inc/nav.php
layout_inc/footer.php
less/
public/css/
public/js/
js/
blank.php
index.php
README.md
styletile.php
styleguide.php

```

1. Setup blank.php page template:
```

```

1. Ensure there is a master, testing & dev branch setup in the repository. 
`git checkout -b <BRANCH NAME>`

1. Once initial project work as been setup then ensure the `README.md` is setup with the following code blocks filled out:

```
# <Project Name>

# Installation
## Gulp Tasks
`npm install --save-dev`

## Bower Packages
`bower install`
```