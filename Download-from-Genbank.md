It is possible to download your desired assembly from [Genbank FTP website](https://www.ncbi.nlm.nih.gov/genome/doc/ftpfaq/), but it is much easier using the provided `download_genbank.py` script.


All you need to do is to
* run `download_genbank.py` in _flatten_ mode so that all files end up in the same folder
* delete not _faa.gz_ files (we download md5checksum.txt files and assembly_report.txt files if you want to check your download)
* gunzip files

```bash
./download_genbank.py -g Escherichia_coli -f -m downloaded/0.input_faa 2>error.txt

cd downloaded/0.input_faa/
find . -name "*.text" -print0 | xargs -0 rm
find . -name "*.gz" -print0 | xargs -0 gunzip
```

type `./download_genbank.py -h` for help on other possible options.

If you need all the files from `a_folder` in GenBank, for any reason, do this:

```bash
./download_genbank.py -a -n -d /genomes/genbank/a_folder all_genbank
```

