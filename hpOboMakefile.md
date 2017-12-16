# Running the Makefile

The travis job runs the makefile in ```src/ontology``` each time a Git commit is made. It can be useful to run the makefile locally to decipher error messages. To do so, we will need to install [owltools](https://github.com/owlcollab/owltools).

```
$ git clone https://github.com/owlcollab/owltools.git
$ cd owltools
$ ./build.sh
```
Assuming you have installed owltools to /my/path/owltools, then we need to makesure that the shell from which we are running the makefile can find it. The following will cd into the correct subdirectory of the HPO repository and set the path and then call make
```
$ cd src/ontology
$ export PATH=${PATH}:/my/path/owltools/OWLTools-Oort/bin/:/my/path/owltools/OWLTools-Runner/bin/
$ make
```
Note that you may need to set the executable flag for owltools as follows
```
$ cd OWLTools-Runner/bin/
$ chmod +x owltools
```

The following error message
```
[Fatal Error] :1:1: Content is not allowed in prolog.
```
probably indicates an error in the OBO parser.
