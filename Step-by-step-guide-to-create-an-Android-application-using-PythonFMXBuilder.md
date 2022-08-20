## Environment Setup

* Download, Install, and set up the Android SDK using the following wiki guide: https://github.com/Embarcadero/PythonFMXBuilder/wiki/Android-SDK-guide
* Download, Install, and set up the Java JDK using the following wiki guide: https://github.com/Embarcadero/PythonFMXBuilder/wiki/Open-JDK-guide
* Leave the **Debugger Settings** as they are, which will be filled automatically:

![PythonFMXBuilderGUI_Debugger_Settings](https://user-images.githubusercontent.com/17174106/185667805-7b77ff5b-9a6d-406a-8956-123c7fb97200.png)

**Now the environment to build an Android application is set.**

## Project Setup

* Click on the option **Project > New project** in the Project explorer section. Enter the name of the Android app that you want to build here. I've set it to **Frames** here as we're using `Frame` component of DelphiFMX package:

![Builder_New_project](https://user-images.githubusercontent.com/17174106/185670666-382e5271-821d-4af7-bc1c-32e80769d2f4.png)

![New_project_window](https://user-images.githubusercontent.com/17174106/185670863-2d386676-534b-45b4-a460-ec9a2ff2560b.png)

* You can check the  "**Create Main File**" option if you want the Builder to create a default main script file for you.
* Add your Python script files and any other supporting project files that you use to create your application. One of the best practices is to take a modular approach in building your application. As per the modular approach, we can write all the implementations in separate Python files and call them from the main application Python file. Here, I added the [`frames.py`](https://github.com/Embarcadero/PythonFMXBuilder/blob/main/Samples/Frames/frames.py) and [`frames_main.py`](https://github.com/Embarcadero/PythonFMXBuilder/blob/main/Samples/Frames/frames_main.py) files from our GitHub samples using **right click on mouse > Add file** on the right-sided Project explorer window. Here, the main application file is `frames_main.py`;

![proj_files](https://user-images.githubusercontent.com/17174106/185675495-b6e5d49c-b984-47dd-a4b4-ccec5d5e7e28.png)


* You can open the files in the editor area by double-clicking the above added files;

![PythonFMXBuilderGUI_editor](https://user-images.githubusercontent.com/17174106/185729112-855a879a-322a-414a-90de-07563b90b3b0.png)

* Update the project settings by going to **Project > Update Project**: 

![PythonFMXBuilderGUI_Update_Proj](https://user-images.githubusercontent.com/17174106/185729149-1330a937-0933-407b-8b3d-f7097e84949f.png)

* It opens up a slider window from the right edge to set up all the Project details.
* You can see the name of your application is already set in the **Application Name** and **Package Name** fields. In my case, it is **Frames**, which we've set at starting:

![image](https://user-images.githubusercontent.com/17174106/171837345-d2ef40b5-8654-4f47-a31d-cd2bb34c3a2f.png)

* Provide the version information in the **Version Info** section. It depends upon your release schedule information.

![image](https://user-images.githubusercontent.com/17174106/170811569-96c34121-777f-4644-8a2a-271ec8d38916.png)

* Let's set up the main file that can be used to run our application in the **Initialization Script Setting** section. Here, we're setting the `frames_main.py` to the main file from our two script files.

![PythonFMXBuilderGUI_Init_script](https://user-images.githubusercontent.com/17174106/185729586-a3c1b8d5-922d-4758-b08a-bccd256960b5.png)

* We're shipping 3 Python versions - `3.8`, `3.9`, and `3.10` as part of the PythonFMXBuilder release. They're compiled on Android-NDK to support Python code on an Android device. You can choose one of those versions in the **Python Settings** section. We also support building apps on both 32 (`arm`) and 64 (aarch64) bit arm architectures.

![image](https://user-images.githubusercontent.com/17174106/170814078-42a72330-fd86-4df9-a970-dfdac8c56c98.png)

* You can set the app icon and splash screen (app start screen) image using the **Application Icons** section. Based on the device screen sizes and screen densities, FMX Builder will choose the image size of your splash screen and icon. You can upload all those sizes to support all screen sizes and resolutions.

![PythonFMXBuilderGUI_App_Icons](https://user-images.githubusercontent.com/17174106/185729723-f956b43e-a813-4182-a5dc-35eadc1842d4.png)

**Note**: After setting all these Project options, press the **Save** button at the bottom.

## Connect your device

First, you need to activate **USB Debugging** on your phone. To do that;

* Open **About Phone** in your Settings, Open **Version** and press few times on the **Build Number**. It shows a message that "You're a developer now". * Then, open **Developer Options** and activate **USB Debugging**. 
* Connect your phone to the computer using a USB cable. It asks you for permission on your phone to "Whether you want to allow USB Debugging on the connected computer?". Press **Allow**.
* Then click on the reload button to load list of devices and select the first device using this "Load Devices" button on the right top corner;

![image](https://user-images.githubusercontent.com/17174106/170819121-4d592620-6580-4c73-964b-b5d2fdfb42cb.png)

## Debugging Applications

We're super excited to say that the FMXBuilder application supports most of the debugging features of modern-day IDEs.

**Note**: For debugging functionality to work, you need to install the TMS FMX UI pack. You can find it at: [tmssoftware.com/site/tmsfmxpack.asp](https://www.tmssoftware.com/site/tmsfmxpack.asp). Otherwise, you can build the raw Memo editor version provided in our release at  [Release v0.7.0 - Embarcadero/PythonFMXBuilder](https://github.com/Embarcadero/PythonFMXBuilder/releases/tag/v0.7.0).

* For debugging, you can set breakpoints at any part of your code by clicking on the line number wherever you want to debug and investigate.

![Screenshot 2022-08-18 234138](https://user-images.githubusercontent.com/17174106/185730310-74ea2f20-cc30-48ec-9727-fb3c73d27e83.png)

* Click on the Debug Project button to enter into debug mode and start debugging the application.

![PythonFMXBuilderGUI_Debug_icon](https://user-images.githubusercontent.com/17174106/185730344-0fedd8ab-0cb7-4451-bc49-1f262a5d223c.png)

* In the debug mode, multiple windows to support debugging will be opened. They are:
  * StackTrace
  * Local Variables
  * Events
  * Breakpoints
  * Threads

![Screenshot 2022-08-18 235027](https://user-images.githubusercontent.com/17174106/185730548-4f1ecc17-93b1-4de0-800b-01799bea69b6.png)

![Local_Variables](https://user-images.githubusercontent.com/17174106/185730560-3afe9b30-f17b-496c-b319-060682eb65a8.png)

![Screenshot 2022-08-18 234138698](https://user-images.githubusercontent.com/17174106/185730569-051730b9-7974-422b-91dd-31f305c7ba65.png)

![Breakpoints](https://user-images.githubusercontent.com/17174106/185730582-e440a805-ce3e-479e-8424-9b725d0a1f25.png)

![Threads](https://user-images.githubusercontent.com/17174106/185730589-1b6764d7-cef5-4800-a1ab-bf144bdc1316.png)

* You can use the multiple controls that are activated in the Debug mode. You can use them to navigate through the debugging process. Each button's functionality is self-explanatory.

![debug_controls](https://user-images.githubusercontent.com/17174106/185730640-fddf50ae-8bf4-43ba-805d-852e2b12e20c.png)

* After you're satisfied with your debugging, you can press one of the **Stop** or **Continue** buttons of the above buttons to finish the debugging process.

## Building, Deploying and Running Applications

We're providing three options for the developers who build applications using PythonFMXBuilder:

![PythonFMXBuilderGUI_Run_Menu](https://user-images.githubusercontent.com/17174106/185730803-263222dc-5f95-43b9-bd39-8ad35b1ea798.png)
y

* **Option 1**: **Build** an Android application (`.apk`) file. You can share your `.apk` file in your internal groups for reviews and validations. To do this, press on the Build button, which generates the `.apk` file in `path\to\FMXBuilder\GUI\Folder\apps\Frames\bin` folder in my case.

![PythonFMXBuilderGUI_Build](https://user-images.githubusercontent.com/17174106/185731083-3d5c9c1c-dc7c-48ba-ac28-d271b0a48203.png)

* **Option 2**: Build and **Deploy* the application to your device directly using the Deploy button:

![PythonFMXBuilderGUI_Delploy](https://user-images.githubusercontent.com/17174106/185731112-7c24474e-d47b-4797-8931-b04390fb16e0.png)

* **Option 3**: **Run** button will implement both Build, Deploy and Run (Launch) your application at once so that your app opens up as it launches.

![PythonFMXBuilderGUI_Run](https://user-images.githubusercontent.com/17174106/185731198-422c13fc-fc71-41dc-9a26-316dd7cb7cf6.png)

**You'll see your application open up on your device or emulator automatically as you Run it. You can iteratively develop for changes in your app and Run to build any Android application of your choice.**