### Compiling 

To compile DREAM, use the `make` command in the `./DREAM` directory of the master machine (this will be the first machine listed in your [machinefile](https://github.com/az-hasan/DREAM/wiki/Required-files#machinefile). 

Then, copy the `dream` executable to all the other machines you will be using. You can do this by issuing an `scp` command from within the directory that contains the executable. An example of how to do so is given below: 
```
    scp dream host3:/path-to-DREAM-directory/DREAM/dream
```
***

### Running
This step assumes all [dependencies](https://github.com/az-hasan/DREAM/wiki/Installation) have been successfully installed. After downloading [DREAM](https://github.com/az-hasan/DREAM), the program needs to be [compiled and copied](https://github.com/az-hasan/DREAM/wiki/Compiling-and-running#compiling) using the previous step. After those steps have been completed, use the following to help you run DREAM.

You run DREAM by issuing the following command, where [input file](https://github.com/az-hasan/DREAM/wiki/Required-files#input-file) and [machinefile](https://github.com/az-hasan/DREAM/wiki/Required-files#machinefile) are provided by you:
```
    mpiexec -f machinefile ./dream input.txt
```
***

### Output
Your output will be in the form of a text file named _Result-QX_, where _X_ is the query number. The query results will look something like [this](https://github.com/az-hasan/DREAM/blob/master/Result-Q2):

```
   <empty result>
```
or [this](https://github.com/az-hasan/DREAM/blob/master/Result-Q4):

```
    <http://www.Department0.University0.edu/FullProfessor4> "FullProfessor4" "FullProfessor4@Department0.University0.edu" "xxx-xxx-xxxx"
<http://www.Department0.University0.edu/FullProfessor2> "FullProfessor2" "FullProfessor2@Department0.University0.edu" "xxx-xxx-xxxx"
<http://www.Department0.University0.edu/FullProfessor8> "FullProfessor8" "FullProfessor8@Department0.University0.edu" "xxx-xxx-xxxx"
.
.
.
```