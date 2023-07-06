# Getting Started
First go to <a href="https://github.com/Hyrdaboo/DwarfGameEngine/releases">releases</a> and download the latest release. How to setup your project obviously depends on your IDE you are using but in this tutorial I'll be using eclipse. <br>
* Extract the archive somewhere on your computer
* Open up eclipse
* Click **Create a project > Java project**
* Name it whatever you like and click finish <br><br>
<p align="center">
<img src="https://github.com/Hyrdaboo/DwarfGameEngine/assets/67780454/627774de-1b93-4373-ab2d-aaf560fdd29c">
</p>

# Configuring build path
* Right click on your project and click <strong>Build Path > Configure build path</strong>
* In the libraries tab click on <strong>Add External JARs</strong>

<p align="center">
<img src="https://github.com/Hyrdaboo/DwarfGameEngine/assets/67780454/75f1b0ff-9238-4980-bab0-c77214bdee34">
</p>

* Choose DwarfGameEngine.jar that you have extracted earlier and click <strong>Apply and Close</strong>
* Now create a new Class name it `Main` and copy-pase this code:
```java
import Demos.DemoSceneLoader;

public class Main {

	public static void main(String[] args) {
		DemoSceneLoader loader = new DemoSceneLoader();
		loader.Initialize(1280, 720, 0);
	}
	
}
```

This will load the demos for you to look at. However there is a small problem that we need to solve and that is the Content Assist not working. It's because we haven't told it which source file the jar uses so let's do that now
* Go to BuildPath again and choose the jar we added earlier and expand it. Click on **Source attachment**
<p align="center">
<img src="https://github.com/Hyrdaboo/DwarfGameEngine/assets/67780454/85dd7f4b-91de-4512-8026-8ceea73954fa">
</p>

* Choose <strong>External Location > External File</strong> and choose the DwarfGameEngineSrc.jar that you have extracted earlier
* Now the Content Assist should work!
* One last step we should before we can check out the demos is we need to add the DemoResource folder to the project. It is located in the archive with the jars so drag and drop it into your project and you are good to go. It should all look like this:
<p align="center">
<img src="https://github.com/Hyrdaboo/DwarfGameEngine/assets/67780454/14c89c0a-3544-494d-a6df-4b7847e3c6d2">
</p>

In the next tutorial we'll look at how we can create our own scenes



