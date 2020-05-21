Welcome to the metaprokka wiki!

## Content
* [Usage](Usage)
* [Output](Output)
* [Changes](Changes) - Version history and differences with Prokka


## What is Prokka
[Prokka](https://github.com/tseemann/prokka) does not need any presentation; it's the most popular automatic annotation pipeline for prokaryotic genomes developed by Torsten Seemann. 

## Why Metaprokka
I started annotating tens of thousands of metagenome assemblies (from public repositories) and realized that the annoying `tbl2asn` was taking time for no practical reason and that the very similar _output.fss_ and _output.fna_ files were consuming a lot of disk space. This led me to start tweaking a metagenome specific version of _Prokka_. The task is hard, and probably if it wasn't _Mokka_ would be already here, but I am happy of a usable compromise for some large scale metagenome projects.


## Citation

This tool is a modified version of Prokka, so if you use it please cite:

* Seemann T. **Prokka: rapid prokaryotic genome annotation**, Bioinformatics 2014 Jul 15;30(14):2068-9. [PMID:24642063](http://www.ncbi.nlm.nih.gov/pubmed/24642063)