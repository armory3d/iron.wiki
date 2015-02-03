1. The first tool that we need is Blender of course. It's completely free, open source and cross-platform. Grab the newest version [here](http://www.blender.org/download/).  

2. Install [git](http://git-scm.com) and [node](http://nodejs.org). Git is used to download dependencies, node is used for build system. Open command line/terminal and enter 'git'/'node' to see if they are available. (Note: on Linux, enter 'nodejs' instead).
  
3. Get test.blend file from [this](https://github.com/luboslenco/fox_project) repo. Save it into a folder with the same name as .blend file, eg. 'test' in this case.  
  
4. Open downloaded .blend file and allow attached script to run.  
![](https://b17c8c2ff20c4ef45a5a39d6a057dd96b361387d.googledrive.com/host/0B22ElR_OUmfdb2lGLUxMYzJHeHM/0.png)
  
5. Locate build section in Render panel. Hit Fetch button to download all needed dependencies into a folder that contains .blend file. This will take a while! (Note: to track progress you can start Blender from console for now).  
![](https://b17c8c2ff20c4ef45a5a39d6a057dd96b361387d.googledrive.com/host/0B22ElR_OUmfdb2lGLUxMYzJHeHM/1.png)
  
6. Once the download is finished, hit Run button to build project and your Blender scene will pop up on screen. (Note: on Windows/Linux select HTML5 target and hit build for now).
![](https://b17c8c2ff20c4ef45a5a39d6a057dd96b361387d.googledrive.com/host/0B22ElR_OUmfdb2lGLUxMYzJHeHM/2.png)  

If you want to test HTML5 locally, open exported folder in command line/terminal and use 'python -m SimpleHTTPServer' to start a local server. Navigate to '127.0.0.1' in WebGL compatible browser and your scene should be displayed. Eventually this process will be automated using the 'Run' button.