We will begin with default Blender scene containing just a single cube, light and camera.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/0.png)  

Let's check if everything is in order by hitting the Run button in the build panel. Our scene will show up on screen.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/1.png)  

Select cube object and scale it up. Rename it to 'Ground'.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/2.png)  

To add behaviours, every object contains a collection of traits. Trait is a script coded in Haxe executed by target object. Objects can contain several collections of traits which makes it easy to reuse them or create prefabs. Let's open object panel and rename assigned collection to 'Ground'. Look for Mesh Renderer in traits list - note it has assigned a Blender material.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/3.png)  

Open node editor to edit assigned material. For now let's just change it's color.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/4.png)  

Switch to object panel and add a new trait. Select 'Rigid Body' type and set mass to 0 to make body static.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/5.png)  

Create a new cube object and place it above the ground.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/6.png)  

Switch to materials panel and create new material for our cube. Name it 'MaterialCube' and adjust color.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/7.png)  

Open object panel and add new trait collection. Double click on it to set it's name to 'Cube'. Create a new trait and select Mesh Renderer type. Assign the material we just created - 'MaterialCube'.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/8.png)  

Add Rigid Body trait - this time keep mass at 1 to make dynamic body.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/9.png)  

Create a few linked duplicates of cube object and stack them above each other.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/10.png)  

Switch to render panel and set clear color.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/11.png)  

Let's make the camera controllable by user. Select Camera object, switch to object panel and add a new trait. Set class name to 'CameraRotator'. This will attach a script into our Camera object that modifies it's transform based on user input. To learn more about scripts see next tutorial.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/12.png)  

Set up camera position so the scene is visible.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/13.png)  

Now we can deploy our project! Switch to render panel, select HTML5 target and hit the 'Build' button. Compiled project will be placed in 'project_root/build/html5' folder. Size of exported files is just 793KB(142KB compressed!).
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/14.png)  

If you want to test html5 locally, open exported folder and use python to start a local server.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/15.png)  

Navigate to '127.0.0.1' in WebGL compatible browser and your scene should be [displayed](https://46df3c7cbfc2a690cedd760a438a088323479478.googledrive.com/host/0B22ElR_OUmfdRFVhLWVrakxjLVU/index.html).
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/16.png)