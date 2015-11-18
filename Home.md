# Requirements
## Dependencies
* nodejs & npm (`sudo apt-get install nodejs npm`)
* bower (`sudo npm install -g bower`)

# Installation
1. Ensure that bootstrap, font-awesome and other project-specific front-end dependencies are installed:
`bower install bootstrap fontawesome` 

1. Install the recommended gulp tasks:
`npm install gulp gulp-less less-plugin-clean-css gulp-watch gulp-bootlint gulp-uglify gulp-jshint jshint-stylish gulp-concat --save-dev`

1. Setup your gulpfile:
```
/*Project Vars*/
var html_dir = ['./*.html', './*.php', './**/*.html', './**/*.php'],
    less_dir = ['./less/style.less'],
    js_dir = ['./bower_components/jquery/dist/jquery.min.js', 
    './bower_components/bootstrap/js/ie10-viewport-bug-workaround.js', 
    './bower_components/bootstrap/dist/js/bootstrap.min.js',
    './js/scripts.js'],
    js_output_dir = './public/js',
    css_dir = './public/css',
    php_dir = ['./*.php', './**/*.php'];

/*Gulp Requires*/
var gulp = require('gulp'),
    less = require('gulp-less'),
    LessPluginCleanCSS = require('less-plugin-clean-css'),
    watch = require('gulp-watch'),
    path = require('path'),
    bootlint  = require('gulp-bootlint'),
    uglify = require('gulp-uglify'),
    jshint = require('gulp-jshint'),
    cat = require('gulp-concat'),
    cleancss = new LessPluginCleanCSS({ advanced: true, keepSpecialComments: 0 });

/*Watch Task*/
gulp.task('watch', function() {


	gulp.watch(less_dir).on('change', function(file) {
		return gulp.src(file.path)
		    .pipe(less({
		      paths: [ path.join(__dirname, 'less', 'includes') ],
		      plugins: [cleancss]
		    }))
		    .pipe(gulp.dest(css_dir));
	});

	gulp.watch(html_dir).on('change', function(file) {
	    return gulp.src(file.path)
		        .pipe(bootlint({disabledIds: ['E001', 'W001', 'W002', 'W003', 'W005']}));
	});

	gulp.watch(js_dir).on('change', function(file) {
        return gulp.src(js_dir)
        .pipe(jshint.reporter('jshint-stylish'))
        .pipe(uglify())
        .pipe(cat('scripts.min.js'))
        .pipe(gulp.dest(js_output_dir));
         });
});

/*JS Lint*/
gulp.task('jshint', function() {
  return gulp.src(js_dir)
    .pipe(jshint())
    .pipe(jshint.reporter('jshint-stylish'));
});



```

1. Setup default file structure:

```
layout/
layout_inc/head-script.php
layout_inc/header.php
layout_inc/nav.php
layout_inc/footer.php
layout_inc/footer-script.php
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
<!DOCTYPE html>
<html lang="en">
	<head>
		<?php require($_SERVER['DOCUMENT_ROOT'].'/layout_inc/head-script.php'); ?>
		<title></title>
	</head>
	<body>
		<?php require($_SERVER['DOCUMENT_ROOT'].'/layout_inc/header.php'); ?>


		<?php require($_SERVER['DOCUMENT_ROOT'].'/layout_inc/footer.php'); ?>		
	</body>
</html>
```

1. Ensure there is a master, testing & dev branch setup in the repository. 
`git checkout -b <BRANCH NAME>`

1. For Font Awesome integration ensure the following line is added to /less/variables.less for font dependency.  Path needs to be relative to compiled stylesheet.

```
//** fonts path for font awesome
@fa-font-path:  "../../bower_components/font-awesome/fonts";
```

1. Once initial project work as been setup then ensure the `README.md` is setup with the following code blocks filled out:

```
# <Project Name>

# Installation
## Gulp Tasks
`npm install --save-dev`

## Bower Packages
`bower install`
```