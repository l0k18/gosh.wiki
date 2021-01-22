## About

After some experience working with various means of connecting different binary applications together dynamically on the [ParallelCoin](https://github.com/p9c/pod) project, I made some nice, but simple and brittle pipe IPC interfaces to handle passing logs around, mostly.

While, for the time being, the go binary plugin interface is mostly limited to Linux only, this is my preferred development environment, and beyond this, I know that I can write implementations involving loading and unpacking Go binary packages for an OS and using this to build binaries that can then be run and attach via the stdio pipe to the child process, and this can be done on all platforms that Go can be built on.

However, since binary plugins are available for linux, building off this little shell that runs Go plugins can speed up the proof of concept, platform support can come later. Though I am unsure at time of writing if Android can support it, I can be sure it would work inside a Termux session, at least.

The initial task is to add a basic GUI to this application, that makes the runner a disposable child process, to deal with the later case that at present plugins cannot be unloaded, should resources become tight, by running the plugin runner as a child process this can be worked around by restarting it.

Later the functionality to load a package from a HTTPS URL, for which a simple microservice that can also return the binary for the linux case (at this point), or instead to clone this directory and build the package wrapped in the non-plugin interface.

The first task, therefore, is to add a basic command to the default shell that can load (and compile, and eventually download and use the platform go distribution) new items, and later, to rebuild these also from source.

## Developer Log

[2021/01/22 starting out](./20210122-starting-out.md)