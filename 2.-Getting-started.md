# Getting started
[The official documentation](https://www.sylabs.io/guides/2.6/user-guide/quick_start.html) does a great job. We try to do a terrible job here by keeping the description short and you less informed because we are physicists. We cover 3 basic operations here.
* How to get a container image
* How to run a container
* How to execute a command in a container

## How to get a container image
A container _image_ is a physical being of a container, and it is simply a file on linux file system. Yes, it's much smaller than a colorful, rectangular steel box you are imagining. Since it is just a file, once you know where it is, you can simply copy the container image to wherever you would like to use from.

### Getting from Singularity-Hub
A [singularity-hub](https://www.singularity-hub.org) keeps the collection of containers from contributors, and you can obtain a container image from there. Here is an example.

`$> singularity pull -n mycontainer.img shub://GodloveD/lolcow`

The above commands downloads [this container](https://www.singularity-hub.org/collections/43) from the singularity-hub where `-n mycontainer.img` is an option flag to specify the name of a container image file in your working directory. `shub://` signifies that the container is from the singularity-hub.

### How to build a container
Take a look at [here](https://github.com/DeepLearnPhysics/playground-singularity/wiki/Build)

## How to run a container
Running a container means executing a pre-defined executable inside the container. You can run a container whether it is in your local storage or on singularity-hub. In the latter case, an image file is automatically downloaded and executed. Here's an example:

`singularity run shub://GodloveD/lolcow`

Or, if you want to run from your local computer, try:

`singularity pull mycontainer.img shub://GodloveD/lolcow`<br>
`singularity run mycontainer.img`

## How to execute a command inside a container
