Numem supports using Exceptions without the garbage collector, to do this a new exception base type, `NuException` is made available.

The catcher is responsible for freeing the exception memory, otherwise it will leak.
A convenience `free` function is provided for NuException to allow this.