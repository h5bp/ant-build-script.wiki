If you don't have the Java Development Kit installed and want to install Ant, here are detailed insructions on how to get up and running with both.

1. Go to http://www.oracle.com/technetwork/java/javase/downloads/index.html and download the Java Development Kit (JDK)
[[download-the-jdk.jpg]]

2. Download the windows version for your machine. If you don't know any better you're probably okay with the 586

[[download-one-of-these-version.jpg]]

3. run the downloaded file

4. accept the defaults but make note of the install location 
[[just-accept-the-defaults.jpg]]
[[choose-the-default-location.jpg]]

5. You should then see this screen. The JDK is installed. 
[[success.jpg]]

6. Now go to http://code.google.com/p/winant/ and "download the latest version"

7. run it. Click next.

[[click-next.jpg]]

8. Accept the default options

[[default-options-for-winant.jpg]]

9. point it to the folder you just installed the JDK into

[[jre.jpg]]

10. Tell it where to put Ant. The default is fine. 

[[tell-it-where-to-put-ant.jpg]]

11. Restart when prompted

12. Once you've rebooted. Hit the start menu, click on Run and then type "cmd." Hit return. Once the command prompt is open type "ant -version." If it looks like the following, you're done!

[[restart-then-test.jpg]]