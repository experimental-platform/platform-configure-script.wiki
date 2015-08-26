## apt-packages File

Experimental platform uses the [dokku apt plugin](https://github.com/F4-Group/dokku-apt). Simply add a file named ``apt-packages`` to the root of your app that lists the required packages.

## Example

An example app that uses node.js and GraphicsMagick can be found [here](https://github.com/experimental-platform/nodejs-hello-world/tree/example_aptfile).

## Advanced

Custom apt repositories and deb packages [are also supported](https://github.com/F4-Group/dokku-apt/blob/master/README.md).