This step assumes all [dependencies](https://github.com/az-hasan/DREAM/wiki/Installation) have been successfully installed. After downloading [DREAM](https://github.com/az-hasan/DREAM), the program needs to be [compiled and copied](https://github.com/az-hasan/DREAM/wiki/Compiling-and-Copying). After those steps have been completed, use the following page to help you run DREAM.

You run DREAM by issuing the following command, where [input file](https://github.com/az-hasan/DREAM/wiki/Running-DREAM#input-file) and [machinefile](https://github.com/az-hasan/DREAM/wiki/Running-DREAM#machinefile) are provided by you:
```
    mpiexec -f machinefile ./dream input.txt
```

Your output will be in the form of a text file.

***

#### Input file

Your input file must be available at the client machine. The input file needs to contain the following:
```
query-number
directory-containing-your-queries
path-to-your-database
debug-level
```
`path-to-your-database` - if your database is in the same folder as the DREAM executable, you just need to provide the name of your database.
***

#### Queries
DREAM processes SPARQL queries. Here is a sample SPARQL query:

```
    select ?A ?B ?C ?D where {
        ?A <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://swat.cse.lehigh.edu/onto/univ-bench.owl#FullProfessor> . 
        ?A <http://swat.cse.lehigh.edu/onto/univ-bench.owl#worksFor> <http://www.Department0.University0.edu> . 
        ?A <http://swat.cse.lehigh.edu/onto/univ-bench.owl#name> ?B . 
        ?A <http://swat.cse.lehigh.edu/onto/univ-bench.owl#emailAddress> ?C . 
        ?A <http://swat.cse.lehigh.edu/onto/univ-bench.owl#telephone> ?D}
```

You will need to save your query in a **query file**, named _QueryX_, where _X_ is the query number. For example, the above query can be saved in a file called Query4. You can look at the [sample query](https://github.com/az-hasan/DREAM/tree/master/LUBMQueries) or look at a list of [LUBM](http://swat.cse.lehigh.edu/projects/lubm/) queries.

Your query files need to be in a folder. You will provide the path to this folder in your [input file](https://github.com/az-hasan/DREAM/wiki/Running-DREAM#input-file). Your query folder (as well as your input file) must be available on your client machine.
***

#### Database
Since DREAM uses the [rdf3x-0.3.8](https://code.google.com/p/rdf3x/downloads/detail?name=rdf3x-0.3.8.zip&can=2&q=) engine, any database you use must be loadable and query-able by rdf3x. A small database called [RDFDB](https://github.com/az-hasan/DREAM) has been provided as a sample.

You must copy your database to all your slave machines. Your database must be available at the same path on all machines. You can do this by issuing an `scp` command as follows (if your current folder is your DREAM directory and your `databases` folder is a subfolder of your DREAM directory):
```
    scp ./databases/myDB host3:/path-to-DREAM-directory/DREAM/databases/myDB
```
***

#### machinefile
Your machinefile must contain a list of the names of the machines you will be using, one per line. If your setup consists of your client, the master and two slaves (slave1 and slave2), your machine file will have:

```
    master.full.domain
    client.full.domain
    slave1.full.domain
    slave2.full.domain
```
Your machinefile must be available on your master machine, in the same folder as the dream executable.
***

#### rdf3x binaries
The rdf3x engine as part of DREAM. The unpacked binaries `id2name` and `rdf3xquery` are provided to you, and must be copied to the master, and all slave machines.