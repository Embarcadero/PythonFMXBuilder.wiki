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
* Add your Python script files and any other supporting project files that you use to create your application. One of the best practices is to take a modular approach in building your application. As per the modular approach, we can write all the implementations in separate Python files and call them from the main application Python file. Here, I added the [`frames.py`](https://github.com/Embarcadero/PythonFMXBuilder/blob/main/Samples/Frames/frames.py) and [`frames_main.py`](https://github.com/Embarcadero/PythonFMXBuilder/blob/main/Samples/Frames/frames_main.py) files from our GitHub samples using **right click on mouse > Add file** on the right-sided Project explorer window;

![proj_files](https://user-images.githubusercontent.com/17174106/185675495-b6e5d49c-b984-47dd-a4b4-ccec5d5e7e28.png)


* Then copy and paste your main application code to the `main.py` code editor space. Here, I copy-pasted the [`frames_init.py`](https://github.com/Embarcadero/PythonFMXBuilder/blob/main/Samples/Frames/frames_init.py) from our GitHub samples;

![image](https://user-images.githubusercontent.com/17174106/171835401-7e905d94-ae4d-44c9-9c0d-dec883afa5de.png)


* Press on the Project button here: 

![image](https://user-images.githubusercontent.com/17174106/170802753-9abbbed3-21c1-4ab9-ad3e-83781e0fa088.png)

* It opens up a slider window from right to set up all the Project details.
* You can see the name of your application is already set in the **Application Name** and **Package Name** fields. In my case, it is **Frames** which we've set at starting:

![image](https://user-images.githubusercontent.com/17174106/171837345-d2ef40b5-8654-4f47-a31d-cd2bb34c3a2f.png)

* Provide the version information in the **Version Info** section. It depends upon your release schedule information.

![image](https://user-images.githubusercontent.com/17174106/170811569-96c34121-777f-4644-8a2a-271ec8d38916.png)

* We're shipping 3 Python versions - `3.8`, `3.9`, and `3.10` as part of the PythonFMXBuilder release. They're compiled on Android-NDK to support Python code on an Android device. You can choose one of those versions in **Python Version** section. We also support building apps on both 32 (`arm`) and 64 (aarch64) bit arm architectures.

![image](https://user-images.githubusercontent.com/17174106/170814078-42a72330-fd86-4df9-a970-dfdac8c56c98.png)

* You can set the app icon and splash screen image using the **Application Icons** section. Based on the device screen sizes and screen densities, you need to choose the image size of your splash screen and icon. In my case, my phone supports `470*320` size splash screen and `96*96` size icon.

![image](https://user-images.githubusercontent.com/17174106/170815529-feeaff7d-f0b9-4fb3-ae20-a4cd882b8540.png)

**Note**: After setting all this Project options press on the **Save** button at the bottom.

## Connect your device

First, you need to activate USB Debugging in your phone. To do that;
* Open **About Phone** in your Settings, Open **Version** and press few times on the **Build Number**. It shows a message that "You're a developer now". * Then, open **Developer Options** and activate **USB Debugging**. 
* Connect your phone to the computer using a USB cable. It asks you for permission in your phone to "Whether you want to allow USB Debugging on the connected computer?". Press **Allow**.
* Then reload the devices list and select your device using this button on the right top corner;

![image](https://user-images.githubusercontent.com/17174106/170819121-4d592620-6580-4c73-964b-b5d2fdfb42cb.png)

## Building and Deploying Applications

We're providing two options for the developers who build applications using PythonFMXBuilder:
* **Option 1**: Build an Android application (`.apk`) file. You can share your `.apk` file in your internal groups for reviews and validations. To do this, press on the Build button which generated `.apk` file in `out\Win64\Release\apps\icon_splash\bin` folder in my case.

![image](https://user-images.githubusercontent.com/17174106/170817607-2ab35d9c-4d1a-4031-b4e1-789c8548e3ff.png)

* **Option 2**: Deploy and launch the application to your device directly using the Deploy button:

![image](https://user-images.githubusercontent.com/17174106/170817879-e058a282-60f8-4c2b-be19-9a27f2a9da91.png)

**You'll see your application open up automatically as you Deploy it in your device**

**You can iteratively develop for changes in your app and deploy to build your desired application**