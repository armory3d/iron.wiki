![](https://0f2d5c545dc547d111ce7102d7b088b7ff07c939.googledrive.com/host/0B22ElR_OUmfda0RRVjl6X3J5clU/0.png)

    package com.luboslenco.test;

    import fox.core.Trait;
    import fox.Root;
    import fox.sys.importer.OgexData;

    class BoxSpawner extends Trait {

        var node:Node;

        public function new() {
            super();

            node = Root.gameScene.getNode("Box");

            motion.Actuate.timer(2).onComplete(spawnBox);
        }

        function spawnBox() {
            var box = Root.gameScene.createNode(node);
            box.transform.x = Std.random(10) / 5 - 1;
            box.transform.y = Std.random(10) / 5 - 1;
        }
    }


![](https://0f2d5c545dc547d111ce7102d7b088b7ff07c939.googledrive.com/host/0B22ElR_OUmfda0RRVjl6X3J5clU/2.png)

![](https://0f2d5c545dc547d111ce7102d7b088b7ff07c939.googledrive.com/host/0B22ElR_OUmfda0RRVjl6X3J5clU/3.png)