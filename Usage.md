## Install

To install, all you have to do is run any of below command in your platform's terminal.

```bash
# via yarn (recommended)
$ yarn add gulp-symfony --dev
# or
$ npm i -D gulp-symfony
```

## Usage

Let's suppose you have a [Symfony Bundle](http://symfony.com/doc/current/bundles.html) named `WebsiteBundle` in which you got assets which need to be built using [Gulp](http://gulpjs.com/).

Inside `Resources/public` folder of your `WebsiteBundle`, create file named `gulptasks.js` similar to below contents.

```js
var G = require('gulp-load-plugins')(),
    path = require('path');

module.exports = function (gulp) {

    gulp.task('css', function () {
        // Make sure to use absolute paths in gulp.src(...)
        return gulp.src(path.join(__dirname, 'css/style.less'))
            .pipe(G.less())
            .pipe(G.autoprefixer({
                browsers: ['last 2 versions', 'ie 10'],
                cascade: false
            }))
            .pipe(G.cssmin())
            .pipe(G.concat('website.css'))
            .pipe(gulp.dest('web/css'))
    });

    gulp.task('fonts', function () {
        var paths = [
            'bower_components/bootstrap/fonts/*',
            'bower_components/font-awesome/fonts/*'
        ];
        return gulp.src(paths)
            .pipe(gulp.dest('web/fonts'));
    });

    gulp.task('js', function () {
        return gulp.src(path.join(__dirname, 'js/script.js'))
            .pipe(G.uglify())
            .pipe(G.addSrc.prepend([
                'bower_components/jquery/dist/jquery.min.js',
                'bower_components/bootstrap/dist/js/bootstrap.min.js'
            ]))
            .pipe(G.concat('website.js'))
            .pipe(gulp.dest('web/js'));
    });
};
```

In your project root, create a file named `gulpfile.js` with following contents:
```js
var gulp = require('gulp'),
    symfony = require('gulp-symfony');

symfony(gulp);
```

That's it. Now if you test run `gulp --tasks`, you will see all your tasks in `src/WebsiteBundle/Resources/public/gulptasks.js` file are now loaded into [Gulp](http://gulpjs.com/) for use.

```bash
$ gulp --tasks
Using gulpfile D:\yourapp\gulpfile.js
Tasks for D:\yourapp\gulpfile.js
├── website:css
├── website:fonts
└── website:js
```