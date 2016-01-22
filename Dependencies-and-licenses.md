### License 

CellProfiler Analyst is distributed under the BSD 3-Clause License

Developed by the Broad Institute
Copyright 2003-2016

The CellProfiler Analyst project is developed in Python and tested under Mac 
OSX 10.10.5, Windows Vista, and to a lesser extent some versions of Linux.

### Run from terminal

Code may be checked out from our GitHub repository here:
https://github.com/CellProfiler/CellProfiler-Analyst
  
To run the developer version, you will need Python 2.7 and the following python 
packages:

 - wx 3.0
 - MySQL-python 1.2.5
 - pysqlite2 (if using SQLite)
 - numpy 1.10
 - scipy 0.16
 - matplotlib 1.4.3 (for plotting functionality)
 - pillow 2.7
 - javabridge 1.0.11
 - python-bioformats 1.0.5
 - scikit-learn 0.17

It might be possible to run CellProfiler Analyst with other versions of Python or
these packages.

CellProfiler Analyst can be run from a terminal as follows:

```
python CellProfiler-Analyst/Cellprofiler-Analyst.py
```

Classifier using MySQL can be sped up by installing the UDF in
mysql_plugins/classify.c. To add this function to MySQL, compile
classify.c to classify.so, and put this in a directory on the
LD_LIBRARY_PATH for MySQL, then execute this statement within MySQL:
mysql> CREATE FUNCTION classifier RETURNS INTEGER SONAME 'classify.so';

### Mailing list

There is a developers mailing list, to subscribe, send mail to cpa-dev-request@broadinstitute.org
with the word 'subscribe' in the subject.
