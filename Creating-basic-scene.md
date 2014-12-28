Following is a preview of workflow used to make games in Blender with Haxe and Kha.  

We will begin with empty scene containing just a single cube in the center and a camera.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/0.png)  

Let's check if everything is in order by hitting the Run button in the build panel. Our scene will show up on screen.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/1.png)  

Select cube object and scale it up. Rename it to 'Ground'.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/2.png)  

To add behaviours to objects, materials contain a special list of traits. Trait is a script coded in Haxe executed by target object. Objects can contain several materials which makes it easy to reuse them or create prefabs. Let's open materials panel and rename assigned material to 'MGround'. Look for Mesh Renderer in traits list and adjust color.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/3.png)  

Add new trait to material and select 'Rigid Body' type. Set mass to 0 to make body static.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/4.png)  

Create a new cube object and place it above the ground.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/5.png)  

Switch to materials panel and create new material. Name it 'MCube', add Mesh Renderer and Rigid Body traits. This time keep mass at 1 to make dynamic body.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/6.png)  

Create a few linked copies of cube object and place them above each other.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/7.png)  

To make ground a little more interesting, select it and enter edit mode. Subidive top face.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/8.png)  

Select every second face, enter vertex paint mode and paint selected faces.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/9.png)  

Switch to render panel and set clear color.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/10.png)  

Let's make the camera controllable by user. Select Camera object, switch to materials panel and add a new trait. Set class name to 'CameraRotator'. This will attach a script into our Camera object that modifies it's transform based on user input. To learn more about scripts see next tutorial.
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/11.png)  

Now we can deploy our project!:) Switch to render panel, select HTML5 target and hit the Build button. Size of exported files is just 842KB(153KB compressed!).
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/12.png)  

Play [HTML5 demo](https://46df3c7cbfc2a690cedd760a438a088323479478.googledrive.com/host/0B22ElR_OUmfdRFVhLWVrakxjLVU/index.html) here(requires WebGL).
![](https://f27bf12690ae0215664c8b82a3dd862f1e3fed8d.googledrive.com/host/0B22ElR_OUmfdVE8tRU5NcGFyZ1k/14.png)