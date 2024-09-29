# Misplaced GnuCash Information

Here you may find information and tips that perhaps should be on the [GnuCash Wiki](https://wiki.gnucash.org/wiki/GnuCash).

## Bulk changes to Security Source Methods
The Finance::Quote quote source you use for many securities or funds no longer works. Or perhaps a new Finance::Quote module has been released and you want to start using that one instead of another used for many of your securities. You are looking for alternative for editing each of your securities in GnuCash's security editor.

If you are comfortable with using the command line, it is possible. 

### <span style="color:red">CAUTION!</span>
Please make backups of your GnuCash data. Done incorrectly the following procedures can corrupt your data and should only be executed by those comfortable with using their computer system's command line.

#### Bulk Source Method Replacement Procedure 1
Using `xmlstarlet`.
From its man page:
"XMLStarlet is a set of command line utilities (tools) which can be used to transform, query, validate, and edit XML documents...".
It is available for Linux, Windows, and Mac OSX. The GnuCash default data file (`/path/to/foobar.gnucash`) is an XML file. If "Preferences->General->Files->Compress files" is selected, the file is compressed as well.

The following steps assume that you have already installed `xmlstarlet` on to your computer. For most Linux operating systems, `xmlstarlet` should be available using the OS software package manager (`apt`, `yum`, etc). Windows and Mac users start at [XMLStarlet Command Line XML Toolkit](https://xmlstar.sourceforge.net/). In examples below the GnuCash data file name is `foobar.gnucash`. The examples will also be Linux centric. In this example we are changing all securities using `yahoo_json` with `financeapi`.

* Save your data file and close GnuCash if it is currently open.
* **IMPORTANT:** Make a backup of your data file. I prefer to make a backup using a different suffix than the "YYYYmmddHHMMSS" GnuCash utilizes. I often save this backup to a location/folder different from what GnuCash uses.
* Copy the GnuCash data file to a work location. Add the suffix `.gz` if it is a compressed file. For me on Linux and Mac, the work location may be something like `~/tmp/` or `~/work/gnucash/`. Example: `cp -p ~/Documents/foobar.gnucash ~/tmp/foobar.gnucash.gz`.
* Change directory to where you copied the data file.    
`cd ~/tmp`
* If the data file is compressed, uncompress the file using `gunzip`. I like to keep the "original" handy.  
`gunzip --keep --force foobar.gnucash.gz`
* Check the copied or uncompressed file using `xmlstarlet`.    
`xmlstarlet val foobar.gnucash` should output `foobar.gnucash - valid`.
* There are 5 default commodity name spaces in GnuCash. "FUND", "NASDAQ", "NYSE", "AMEX", and "EUREX". Unfortunately my knowledge of `xmlstarlet` and `XPath` is limited. I do not yet know how to select multiple paths in a single `xmlstarlet` edit (`ed`) command. This also means I do not yet know how to just change the quote source from more than one other quote source at a time.
* The namespace "currency" has a quote source of "currency" and this is **not** to be changed. To change the quote source for all securities except for currencies:    
`xmlstarlet ed -u '/gnc-v2/gnc:book/gnc:commodity[(cmdty:space!="CURRENCY" and cmdty:quote_source="yahoo_json")]/cmdty:quote_source' -v 'financeapi' foobar.gnucash`
* Or, to change the quote source for only "NASDAQ" stocks:    
`xmlstarlet ed --inplace -u '/gnc-v2/gnc:book/gnc:commodity[(cmdty:space="NASDAQ" and cmdty:quote_source="yahoo_json")]/cmdty:quote_source' -v 'financeapi' foobar.gnucash`
*