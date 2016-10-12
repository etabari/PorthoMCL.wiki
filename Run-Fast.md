
It's possible to run porthomcl without reading the manual or tweaking the parameters. To this end we have provided `porthomcl.sh`.

All you need to do is to put all your protein fasta files inside a specificly named folder `0.input_faa` which is inside a container folder, just like the sample folder provided in this repository.

If you have a `container/0.input_faa` set up with all your fasta files inside the `0.input_faa`, all you need to do is to run:

```bash
porthomcl.sh container
```
## Requirements and options

you have to install all the requirements listed above.

The syntaxt to run PorthoMCL is as follows: 	
```bash
porthomcl.sh [OPTIONS] container_folder
```
Options can be: 


|  Options|                			|    Description                                                              
|--------|--------------------------|-----------------------------------------------------------------------------
|   -h   | --help 	 			    | Prints this help.              
|   -f   | --field	  		| ID Field in input Fasta Files (default=1)
|   -t   | --num_threads	  		| An integer number identifying the number of processes/threads to be used (default=4)
|   -s   | --startat				| Step to start at, in cace you stopped after a specific step, you can restart by runing from a step (values: 1-8. default=1)         
|   -e   | --endafter				| Step to finish after, in cace you want to stop after a specific step, such as running the blasts. (values: 1-8. default=8)    
|   -l 	| --lib  					| The location of PorthoMCL files (you can alternatively add that location to your $PATH)
|    | --wait	| wait for a key press after each step

Example:

Run PorthoMCL for the provided sample, from the repository folder

```bash
./porthomcl.sh -t 8 -f 4 sample
```

## Protein ID Field

Note that, with `-f` parameter you can select which field in the input file to be used. In this example we are using the 4th column of the header which for the following line will be `NP_414542.1`.
```
>gi|16127995|ref|NP_414542.1| thr operon leader peptide [Escherichia coli str. K-12 substr. MG1655]
```
Newer Genbank assemblies, the header is formatted as: 
```
>AAC73112.1 thr operon leader peptide [Escherichia coli str. K-12 substr. MG1655]
```
So you'll be using `-f 1` to get `AAC73112.1`.
