## Requirements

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
## If you're on Mac or Linux...

You've got all your dependencies pre-installed, likely. You need to install ant-contrib to get the build script working.

On Linux use 

* Red Hat: `yum install ant-contrib`.
* Debian/Ubuntu `aptitude install ant-contrib` or `apt-get install ant-contrib`

On Mac, install [MacPorts](http://www.macports.org/install.php) and then do `sudo port install ant-contrib`. 

## If you're on Windows...

- Get the [[Java JDK|http://www.oracle.com/technetwork/java/javase/downloads/index.html]] (JRE isn't enough).
- Get [[WinAnt|http://code.google.com/p/winant/]] and point the installer to `Program Files/Java/jre6/bin/`
- For detailed information on installing Ant for Windows, see:
 - [[step-by-step command line instruction by Nicholas Zakas|http://www.nczonline.net/blog/2012/04/12/how-to-install-apache-ant-on-windows/]] 
 - [[Our own point and click version-complete with screen shots|Detailed-Ant-Installation-Instructions]]

## Using the Build Script

* 1) Mac users, open the application "Terminal".  

Windows users you can open command line interface by doing Start Menu > Run > `cmd.exe` 

Alternatively, on Windows 7, you can open the PowerShell application or, if you chose the right option when installing Git, Git Bash. 

Windows users, we also created a friendly `runbuildscript.bat` file for you if you'd like to avoid the command line and navigate to the build directory within your project. 

For those of you new to terminal or command line, use the change directory command followed by the directory path. For example...

    cd sites/your-site/build/

> Note: To ensure you've navigated to the correct directory, you may want to now check the files within the current directory. Mac users can type "ls" in terminal. Windows users should type "dir" in command line. If the file list returned is what you were expecting, move to step 2. Otherwise, check the directory location in Finder or Windows Explorer and start over.

* 2) Next, simply type:

    ant build

The H5BP build script will begin to run and compress your files.  At the very end you should see "BUILD SUCCESSFUL" followed by the total time it took to build.

* 3) Now, look in your H5BP project folder and see that there is a newly created "publish" directory within your project.  Inside, you will find your minified CSS, JS and along with duplicates of the files from your original directory. This new set of files within "publish" is your production code.  The site should look and function the same in browser as it did before, but only now faster!

> Note: If your new pages do not render in browser the same as they did before your ran the build script, visit the [[troubleshooting]] page.

## Going Further

There are a few different build options:

    ant build     # minor html optimizations (extra quotes removed). inline script/style minified (default)
    ant buildkit  # all html whitespace retained. inline script/style minified 
    ant basics    # same as build minus the basic html minfication
    ant minify    # same as build plus full html minification
    ant text      # same as build but without image (png/jpg) optimizing

Your build will be added to the `publish/` folder. **BOOM!** you're done.