* You can override what folders and files you want to operate on in `project.properties`. All the default configuration is in `default.properties` which you can use as a template for your configuration work on your own projects.  

* If you want to do advanced work you might also need to dig into the `build.xml` to make stuff happen. 

* Adding new 'pages' (html, php, etc) is handled by adding files to the `file.pages` property

**You must wrap any scripts to concatenate in a pair of specially constructed comments. These look like this:**

*legacy version (pre 1.0)* ([[What version are you running?]])
```html
    <!-- scripts concatenated and minified via build script -->
    <script src="js/plugins.js"></script>
    <script src="js/main.js"></script>
    <!-- end scripts -->
```

*1.0 and greater*
```html
  <!-- //-beg- concat_js -->
  <script src="js/plugins.js"></script>
  <script src="js/main.js"></script>
  <!-- //-end- concat_js -->
```

If you do not wish a script file to be concatenated and minimized, you should link to it outside of those two lines. 
