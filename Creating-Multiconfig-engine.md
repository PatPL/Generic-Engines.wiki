As of 0.7 you can create engines with multiple engine configurations. This tutorial will show you how to create your own Multiconfig engine using the example of [J-2](https://en.wikipedia.org/wiki/Rocketdyne_J-2#Specifications)

***

First, create a new engine, mark it as active and set Polymorphism to 'Multiconfig Master'. Then enter values of the base variant of the engine.

![](https://imgur.com/xSSKXxN.png)

***

Next, either create another engine or duplicate the previous engine. Set its Polymorphism to 'Multiconfig Slave' and set previous engine as its master. You might have noticed, that some values were greyed out. They can't be changed, and will inherit master's values.

![](https://imgur.com/7ISi0Ar.png)

***

Then, export the engines. If you encounter any validation errors, Press 'Validate' to see a list of the errors. You can't export engine list with validation errors.

The engine should show up in game. You can change the config using 'Engine Show GUI' button in VAB/SPH.

![](https://imgur.com/89Wazve.png)
![](https://imgur.com/VtcfQec.png)