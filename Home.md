# Singularity Playground
This wiki covers the basics of how to use a _singularity container_. What's _singularity_ (in a sense of the subject software)? What's a _container_? Those questions are where we start below :) For full documentation, [read official documentation](https://www.sylabs.io/docs/). This wiki page is meant to be shorter and more efficient to learn our use in [DeepLearnPhysics](http://www.deeplearnphysics.org).

You don't really need to read what's in below of this page. Go read the [requirements](1.-Requirements) and [getting started](2.-Getting-started). Those should be enough for you to run a program. Soon or later you probably want to start building your container, and we discuss that [here](3.-Creating-an-image).

## What's _singularity_?
If you google it, likely you find its meaning as the no-return point where A.I. surpass human (yay!), a point where the math requires you to take a college senior level real analysis course. In this context, it means a particular _container_ software technology started by a team of developers at the Lawrence Berkeley National Lab (LBNL). You can read the [wikipedia page](https://en.wikipedia.org/wiki/Singularity_(software)) about it. We don't dig any further here. 

## What's a _container_?
I give my descriptions later. But if you want to learn from a better source, here are a few suggestions:
* Brett Virren's [blog post]() on WireCell software
* Docker [documentation](https://www.docker.com/resources/what-container) (docker is a yet another container software)
* Singularity [documentation](https://www.sylabs.io/guides/2.6/user-guide/introduction.html)
... in the order of easiness to read (with my personal bias).

**Lengthy description**: a container is a unit of software designed to be portable onto various computing platforms. When we write a program, it depends on more basic (and often many) libraries. In order to execute this program, all dependent libraries need to be provided together. Otherwise this program cannot be run on a different platform. A container addresses this issue by defining all collections of basic libraries as a portable unit.

**In short**: a container ships/provides a whole operating system *except for* the kernel to execute your program. 

## What differentiate a container from VM?
The last point is a key that differs a container from a _virtual machine_. While running a virtual machine (VM) requires running an independent operating system's kernel per instance, a container can use the host platform's kernel. This reduces much of resource usage per a running container instance (and hence a burden on the host platform). The idea is that, "hey, to run your python script, I don't need to be running kernel..." ;)
