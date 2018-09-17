# zcmp,zdiff

zcmp is a command line utility for computer systems that use Unix or a Unix-like operating system. It compares two compressed files which are compression via gzip writes the results to the standard output.  Zcmp and zdiff are used to invoke the cmp or the diff program on files compressed via gzip.  All options specified are passed directly to cmp or diff.  If only 1 file is specified, then the files compared are file1  and
       an  uncompressed file1.gz.  If two files are specified, then they are uncompressed if necessary and fed to cmp
       or diff.  The exit status from cmp or diff is preserved.

**Example:-** zcmp f1.txt.gz f2.txt.gz

**Example:-** zdiff f1.txt.gz f2.txt.gz

