We already learned how to compose scene and create behaviours using traits. This time we will build the most basic game and show how to script custom traits. Start up our default scene.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/0.png)
  

Move camera on top of the scene.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/1.png)
  

Move cube left, scale it so it looks like a bat and rename it to 'Bat1'. Set collection name to 'BatPlayer'. Adjust color of assigned material in node editor.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/2.png)
  

Create a duplicate of bat and move it right. Create a new collection, name it 'BatOpponent' and add Mesh Renderer trait. Assign a new material named 'MaterialOpponent' and adjust color in node editor. Assign newly created material to Mesh Renderer.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/3.png)
  

Create a new sphere in the center, scale it down and rename it to 'Ball'. Create a new collection named 'Ball' and add Mesh Renderer trait. Assign a new material 'MaterialBall' and assign it to Mesh Renderer.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/4.png)
  

Instead of moving objects on our own, we will use physics system. Select Bat1 and create Rigid Body trait. Set mass to 1000 so the bat will be heavier than ball. Now we want to let player control the bat. Create a new trait and set class to PlayerController.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/5.png)
  

Let's prepare our PlayerController script. Switch to text editor mode, make new text file and name it 'PlayerController.hx'. Hit 'Save As' button and save the file in the same directory as specified in 'Package' property in build panel.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/6.png)
  

    package com.luboslenco.test;

    import fox.math.Math;
    import fox.core.Trait;
    import fox.core.IUpdateable;
    import fox.trait.Input;
    import fox.trait.Transform;
    import fox.Root;

    class PlayerController extends Trait implements IUpdateable {

        @inject
        var input:Input;
        
        @inject
        var transform:Transform;

        public function new() {
            super();
        }
        
        public function update() {
            transform.y = (-(input.y / Root.h) * 2 + 1) * 8;
            transform.y = Math.clamp(transform.y, -6, 6);
        }
    }
  

The resulting script will look like this.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/7.png)
  

Select 'Bat2', create Rigid Body and set mass to 1000. We want to let simple AI control this bat. Create a new trait and set class to AIController.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/7_2.png)
  

    package com.luboslenco.test;

    import fox.core.Trait;
    import fox.core.IUpdateable;
    import fox.math.Math;
    import fox.sys.Time;
    import fox.trait.Transform;
    import fox.Root;

    class AIController extends Trait implements IUpdateable {
        
        @inject
        var transform:Transform;
        var ballTransform:Transform;

        public function new() {
            super();

            Root.registerInit(init);
        }

        function init() {
            ballTransform = Root.getChild("Ball").getTrait(Transform);
        }
        
        public function update() {

            if (Math.abs(transform.y - ballTransform.y) > 0.1) {

                var side = (transform.y > ballTransform.y) ? -1 : 1;
                
                transform.y += 15 * Time.delta * side;
                transform.y = Math.clamp(transform.y, -6, 6);
            }
        }
    }
  
Finally, select 'Ball', create Rigid Body and set type to Sphere. We want to move the ball and reset it when it goes out of screen. Create a new trait and set class to BallController.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/8.png)
  

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/9.png)
  


![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/10.png)
  


    package com.luboslenco.test;

    import fox.core.Trait;
    import fox.core.IUpdateable;
    import fox.math.Math;
    import fox.math.Vec3;
    import fox.trait.Transform;
    import fox.trait.RigidBody;
    import fox.Root;

    class BallController extends Trait implements IUpdateable {
        
        @inject
        var transform:Transform;

        @inject
        var body:RigidBody;

        public function new() {
            super();
            
            Root.registerInit(resetBall);
        }
        
        function resetBall() {
            transform.pos.set(0, 0, 0);

            var forceX = Std.random(2) == 0 ? -10 : 10;
            var forceY = Std.random(100) / 10 - 5;
            body.setImpulse(transform.pos, new Vec3(forceX, forceY, 0));
        }
        
        public function update() {
            if (body.collided) {
                var vel = body.linearVelocity;
                vel.x *= 5;
                vel.y *= 5;
                
                vel.x = Math.clamp(vel.x, -20, 20);
                vel.y = Math.clamp(vel.y, -20, 20);
            }
            
            // Out of screen
            if (transform.x < -15 || transform.x > 15) resetBall();
        }
    }
  


We want the ball to bounce when it hits top or bottom of screen. Create a new cube, scale it and move up. Set name to 'Wall1'.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/11.png)
  

Add Rigid Body and set mass to 0 to make it static. We will not add a Mesh Renderer trait so the mesh will be invisible.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/12.png)
  

Create a linked duplicate of wall object and move it down.
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/13.png)
  

Switch to render panel and set gravity to 0,0,0 so our objects won't fall down. Adjust clear color as you wish. Hit 'Run' to play the game!
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/14.png)
  

Play [HTML5 demo](https://1ad6074cd7ce43c1d4bad9b9ec068d25634d98a3.googledrive.com/host/0B22ElR_OUmfdM3VKS1FZZEdQOGM/index.html) (requires WebGL).
![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/15.png)