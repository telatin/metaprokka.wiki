# Changes

MetaProkka version is just a progressive number appended to Prokka version.

* **Release 1**
  * The binary is now called `metaprokka`, to coexist with the original version in the same environment.
  * Metagenome mode is now the default. An `--isolate` mode will revert but that's not the purpose of metaprokka, and will not be tested. 
* **Release 0**
  * When in `--metagenome` mode will not run `tbl2asn` and will not use `-c` in prodigal
  * Changed log output, coloured for standard error
  * Will delete the '.fna' file with the original contigs, and also the '.fsa' file if running in `--metagenome` mode.