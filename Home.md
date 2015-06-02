# Welcome to the pwiz-mzdb wiki!

## Project layout description

We follow the layout described [here](http://proteowizard.sourceforge.net/layout.shtml) for creating a project depending on Proteowizard. Code conventions and more details about pwiz subfolders are also described in this webpage.

The root sources directory looks like this:
<pre>
<code>
root
    build   [everything is built here]
    doc   [documentation]
    example_data   [some example data files]
    libraries   [3rd party library archives]
    pwiz   [main source tree -- all Apache licensed]
    pwiz_aux   [non-Apache licensed contributed code]
    pwiz_tools   [source code for tools]
    pwiz_mzdb  [source code for writing/reading mzDB files] 
</code>
</pre>

The <code>pwiz-mzdb</code> contains several directories:
<pre>
<code>
    mzdb
        lib [static libraries dependancies + source code of some libs]
        reader [source code for reading mzDB files]
        threading [source code threading queues]
        utils  [source code used in both 'reader' and 'writer']
        writer [source code for writing mzDB files]
    raw2mzDB.cpp entry point
</code>
</pre>

## Dependancies

pwiz-mzdb depends on pwiz for its data model, which is statically linked during link phase.
There are also additional dependancies such as:

* sqlite (included in last version of proteowizard)
* getopt_pp: a library for reading command line arguments
* kyoto_cabinet: only used for during signal reconstruction process, i.e. conversion of mzDB to mzML for example.
* pugixml: library for reading/writing XML data (i.e. param tree).

These library which source code is available in <code>pwiz_mzdb/mzdb/lib</code> are compiled then statically linked.

We also have a major dependancy on Ceres-solver. Due to the difficulty of compiling it on Windows, a static library is provided and linked directly.


## Global classes description

## Compilation options

## IDE