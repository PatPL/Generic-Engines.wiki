As of GE 0.6.0 you can create your own SRBs. This page will guide you through the process of creating your own SRB.

[If you haven't read the First engine guide, click here.](https://github.com/PatPL/Generic-Engines/wiki/Creating-your-first-engine)

***
Create a new part.

![](https://imgur.com/bZRXpr7.png)
***
Set engine's Type to Solid. This will setup the SRB behaviour on the engine: No ullage, No thrust control in flight, no way of shutting down the engine while lit. Other than that, its icon on the staging list will change to SRB.

![](https://imgur.com/rH4SXu4.png)
***
Select the solid propellant. Solid propellants in 0.6.0: SolidFuel, HNIW, HTPB, NGNC, PBAN, PSPC

![](https://imgur.com/CBSaq0b.png)
***
Choose SRB model and plume (This step is not necessary. SRB will work even with LF engine model. It'll just look wrong)

![](https://imgur.com/U5n9eZD.png)
***
(Optional) You can set up the thrust curve. It'll make the thrust depend on how much fuel you have left. This particular thrust curve will gradually lower the thrust during burn, and quickly lower the thrust near the end. Low amount of thrust will allow to safely jettison the booster, while it's still emmiting plume. [IRL](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d7/STS-1_The_Shuttle%27s_Solid_Rocket_Boosters_break_away_from_Columbia%27s_External_Tank.jpg/210px-STS-1_The_Shuttle%27s_Solid_Rocket_Boosters_break_away_from_Columbia%27s_External_Tank.jpg) [KSP](https://imgur.com/TENW6Ys.png)

![](https://imgur.com/a5ZEfMo.png)
***
Lastly, you have to create a tank in the engine. The menu will suggest avaiable volume based on chosen model, and size. I'd recommend sticking to this value.

![](https://imgur.com/sJAJwn9.png)
***
Now, that all SRB-critical settings were set, you can change other options. After you're done, export the engine. Don't forget to check the 'Active' checkbox.

![](https://imgur.com/PDeLTBN.png)
***
That's it! Your SRB should be in the game. Enjoy!

![](https://imgur.com/BPrspkK.png)