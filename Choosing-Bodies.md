In order to optimize your trajectories, the website has to know which celestial body your trajectory is around. This page contains the methods for inputting celestial bodies into the website.

Choosing Bodies
===============
Celestial bodies from many popular systems (Stock, OPM, GPP, JNSQ, and RSS) have been included by default. To choose one of them, follow the following steps (example is Mars from RSS):<br>

**1.** Scroll down to the section "Body Parameters". It should look like this:<br>
<img src="https://github.com/ArolaunTech/ascent/assets/137230773/bac9c36e-e5e1-4925-8fd6-d11d79d9dd33" alt="Kerbol description" width="300"/>

**2.** Select the system your celestial object is from using the "Solar System" dropdown.<br>

**3.** Select your celestial body from the "Object" dropdown. The object and its properties should appear below the dropdowns, and you should see this:<br>
<img src="https://github.com/ArolaunTech/ascent/assets/137230773/9ba251f9-e10d-4557-915f-a05dc1ba3055" alt="Mars description" width="300"/>

The object visualization may not look at all like the real object your have selected. **This is fine!** Just make sure that the properties (mass, radius, atmosphere, etc.) match up.

Loading Custom Bodies
=====================
Oftentimes you will want to load a celestial body not included by default. In order to do so, follow these steps (example is Suluco from Kcalbeloh):<br>

**1.** Download the source code of the mod your celestial body is from.<br>

**2.** Most of the time the code will be in a zip file. Expand this file.<br>

**3.** Find where the mod keeps its .cfg files for defining the planets. Most of the time their names will follow the pattern (Object Name).cfg.<br>
<img src="https://github.com/ArolaunTech/ascent/assets/137230773/aeb79b9d-eddf-4a0b-aadf-f2c469a06e4f" alt="cfg folder" height="300"/><br>

**4.** Under the "Body Parameters" section, change the "Object Source" dropdown to "Import .cfg".<br>
<img src="https://github.com/ArolaunTech/ascent/assets/137230773/3335616e-f32e-44d8-a426-3a7c911b52c7" alt="object source" width="500"/><br>

**5.** Right under that dropdown, there is a button that says "Import .cfg". Click it and select the config file for the object you want to import.<br>
<img src="https://github.com/ArolaunTech/ascent/assets/137230773/ca1ca20a-c816-461d-ba4e-ad8cbdb9b279" alt="choosing Suluco" width="500"/><br>

**6.** The site will read the config file you upload and display the properties of the object. If the object visualization looks off, **do not worry!** This does not affect the actual simulation. **However, if the actual properties (mass, radius, etc.) are off, be sure to report it as an issue!**<br>
<img src="https://github.com/ArolaunTech/ascent/assets/137230773/c7bae4fc-3017-4107-8288-ab1a1ece9344" alt="Suluco" width="500"/>

