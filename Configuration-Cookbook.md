#**(needs updating)**

The following outlines some basic (and not so basic) tasks that you might need to accomplish when using the build script. 

As always, feel free to pitch in and add your own examples. 

### Wordpress integration

Check out Jay George's wordpress screencast videos: http://www.jaygeorge.co.uk/1-html5-buildscript-wordpress-1/

Using the build script on a Wordpress theme introduces a significant problem: Wordpress themes are installed to a website's `/wp-content/themes/<theme-name>` directory while the build script's output references the minified/concatenated files in a relative URI as `js/scripts-xxxx.min.js`. Therefore, output of the build script will reference files in the wrong location.

To make the build script output files that reference the correct url `/wp-content/themes/<theme-name>/js/scripts-xxxx.js`, the build.xml file must be modified. Edit the 2 regular expressions near lines 599 (for js) and 699 (for css) to include the Wordpress PHP that dynamically references the theme's folder: (the line to add is indented)

    <replaceregexp match="&lt;!-- scripts concatenated [\d\w\s\W]*?!-- 
    end ((scripts)|(concatenated and minified scripts))--&gt;" 
    replace="&lt;script src='
        &lt;?php bloginfo('template_url'); ?&gt;/
    ${dir.js}/scripts-${build.number}.min.js\'&gt;&lt;/script&gt;" flags="m">

### Basic Tasks

Almost every project that uses the build script will need to add/delete or move files and folders from the build script. In the simplest cases this can be achieved by editing the `project.properties` file included in `build/config/`

#### Moving and renaming folders

For something as simple as changing the name of the CSS directory from "css" to "styles" add the following to the "Directory Structure" section

     # Directory Structure
     #
     # Override any directory paths specific to this project
     #
     dir.css	= styles

Some folks like to park static assets in a separate folder to segregate them out from the rest of the application code. If, for example, you wanted to move all of your static files to a folder named "_assets", your Directory Structure section would look something like this:

     # Directory Structure
     #
     # Override any directory paths specific to this project
     #
     dir.js = _assets/js
     dir.css = _assets/css
     dir.images = _assets/images

#### configure deep nested files

There is a special syntax one could use to include or exclude deep nested files in config.

For example, if you put compass source files inside css/src/ folder. but if you are using a setting like the one below, the build script still includes scss files in the build result.

```
file.exclude = *.scss
```

To solve this issue, you could use the syntax below:

```
file.exclude = **/*.scss
```

## Hooking your assets up to a CDN

Read this [guide by Justin Ribeiro on CDN'ing your build script](http://justinribeiro.com/chronicle/2012/02/06/adding-cdn-path-to-the-html5-boilerplate-build-script/)

## Easy VCS-based deployment

Check out the entire repo incl the `build/` folder onto your server. 

Then go into `build/` and run ant.

Then drop this into the top of your .htaccess:

    RewriteEngine On
    RewriteCond $1 !^yourapp/publish/
    RewriteRule ^(.*)$ yourapp/publish/$1 [L]
    # and change yourapp to your actual checkout folder name

This allows you to serve a subfolder as if its the root of your site. So now to update production you can just to do a `git pull && cd build && ant build` or what have you, whenever you want it updated.
