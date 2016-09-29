#Introduction

PorthoMCL is a fast and easy to run tool for identifying orthology among any number of genomes with minimal requirements. PorthoMCL will facilitate comparative genomics analysis with increasing number of available genomes thanks to the rapidly evolving sequencing technologies.

The workflow of PorthoMCL is similar to that of OrthoMCL. However, instead of depending on an external database server, PorthoMCL uses a sparse file structure for more efficient data storage and retrieval.

PorthoMCL is much faster and scalable than OrthoMCL.


# Quick and Easy Run

It's possible to run porthomcl without reading the manual or tweeking the parameters. To this end we have provided `porthomcl.sh`.

All you need to do is to put all your protein fasta files inside a specificly named folder `0.input_faa` which is inside a container folder, just like the sample folder provided in this repository.

If you have a `container/0.input_faa` set up with all your fasta files inside the `0.input_faa`, all you need to do is to run:

```bash
porthomcl.sh container
```
