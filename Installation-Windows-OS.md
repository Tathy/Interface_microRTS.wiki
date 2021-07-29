Here, we have the steps to run our interface in your Windows OS.

1. Install JDK14 (JDK14-jdk-14_windows-x64_bin.exe) using the link -> https://www.oracle.com/java/technologies/javase/jdk14-archive-downloads.html. If you got yourself stuck, please see the tutorial https://java.tutorials24x7.com/blog/how-to-install-java-14-on-windows.
2. After installed JDK14, you need to download JavaFX into your JDK14. To download the JavaFX go to the link https://gluonhq.com/products/javafx/ and download the [version11](https://gluonhq.com/download/javafx-11-0-2-sdk-windows/).

> The file **openjfx-11.0.2_windows-x64_bin-sdk** is a zip file that contains all libs necessary to run the project. 

3. Extract the **openjfx-11.0.2_windows-x64_bin-sdk.zip** in any directory of your interest and look for a folder called _bin_ and _lib_ inside of the JavaFX folder. All content of the folder _bin_ and _lib_ needs to be copied to the jdk-14, typically installed in the directory _C:\Program Files\Java\jdk-14\bin_ and _C:\Program Files\Java\jdk-14\lib_. Please, agree with any replacement warning. 

4. With the environment set up, download the package (zip) for Windows at this [LINK](https://github.com/Tathy/Interface_microRTS/tree/master/Contents_Windows), and extract it.
5. Open a CMD prompt, go to the folder where you had to extract the MicroRTS Interface, and run the application using the command
> java -jar MicroRTS.jar
6. If you find any trouble please send us an email at rubensolv@gmail.com.