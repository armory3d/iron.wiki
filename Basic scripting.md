![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/0.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/1.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/2.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/3.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/4.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/5.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/6.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/7.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/8.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/9.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/10.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/11.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/12.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/13.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/14.png)

![](https://googledrive.com/host/0B22ElR_OUmfdbkpDVGNCTmhmd1U/15.png)


asd
    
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

asd

    package com.luboslenco.test;

    import fox.core.Trait;
    import fox.core.IUpdateable;
    import fox.math.Math;
    import fox.sys.Time;
    import fox.trait.Transform;
    import fox.trait.RigidBody;
    import fox.Root;

    class AIController extends Trait implements IUpdateable {
        
        @inject
        var transform:Transform;
        var ballTransform:Transform;

        @inject
        var body:RigidBody;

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


asd
    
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
                var vel = body.body.linearVelocity;
                vel.x *= 5;
                vel.y *= 5;
                
                vel.x = Math.clamp(vel.x, -20, 20);
                vel.y = Math.clamp(vel.y, -20, 20);
            }
            
            // Out of screen
            if (transform.x < -15 || transform.x > 15) resetBall();
        }
    }




Play [HTML5 demo](https://1ad6074cd7ce43c1d4bad9b9ec068d25634d98a3.googledrive.com/host/0B22ElR_OUmfdM3VKS1FZZEdQOGM/index.html) (requires WebGL).