##Compiling and Copying

To compile DREAM, use the `make` command in the `./DREAM` directory of the master machine (this will be the first machine listed in your [machinefile](https://github.com/az-hasan/DREAM/wiki)). 

Then, copy the `dream` executable to all the other machines you will be using. You can do this by issuing an `scp` command from within the directory that contains the executable. An example of how to do so is given below: 
```
    scp dream host3:/path-to-DREAM-directory/DREAM/dream
```