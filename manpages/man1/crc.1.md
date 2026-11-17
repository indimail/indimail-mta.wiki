# NAME

crc - checksum files

crcdiff - compare two crc lists and report the difference

# SYNOPSYS

**crc** \[-wdlv\] \[-i *initial_crc*\] \[-t *tag*\] file ...

**crcdiff** \[-Cdi\] \[-c *critical_list*\] *crclist* *crclist*

# DESCRIPTION

For each file, **crc** calculates and prints a POSIX 32-bit CRC in
hexadecimal. With the -v option it additionally prints file permissions,
file owner, group and the file name. It is typically used to validate
files transferred between different systems, and is useful in detecting
subtle disk corruption. **crc** uses a checksum compatible with the DOS
version of **crc**, the 32 bit CRC used by PKZIP version 0.9. as well as
the "crc" command in ZCOMM and Professional-YAM (high reliability
communications programs).

The 32-bit CRC used is the frame check sequence in ADCCP (ANSI X3.66,
also known as FIPS PUB 71 and FED-STD-1003, the U.S. version of CCITT's
X.25 link-level protocol).

**crcdiff** compares two crc lists and reports the differences.

      changed    - crc changed without date change 
      replaced   - crc + date changed
      permiss    - permissions changed
      own/grp    - owner or group changed
      deleted    - 
      added      - Print the info for the new file
      WARNING L1 - Changes to setuid, setgid files
      WARNING L2 - Changes to file in critical_list

**crcdiff** reads the two crc lists into memory once and is indexed with
hash tables. The hash function is djb2 (h = h\*33 + c, starting at
5381). So the run time of **crcdiff** is proportional to the size of the
two files.

To generate *crclist* you can use

     find / -print | sort | xargs crc -v > crc_file

or

     crc -Rv -f list_file -o crc_file

to generate a crc list. See the **EXAMPLES** section for more usage
options.

# CRC OPTIONS

**-b**  
Eliminate broken links. If passed, **crc** will skip symbolic links that
points to non-existing files

<!-- -->

**-s**  
Follow symlinks. This option makes **crc** call stat(2) after a
lstat(2). Along with -b option, broken symlinks can be detected

<!-- -->

**-d**  
Display the crc in decimal format

<!-- -->

**-e *exclude_file***  
Excludes files, directories, or paths matching entries listed in
*exclude_file*. Entries can be exact matches, prefix matches (respecting
directory boundaries), simple patterns, or regular expressions (if
**-r** is enabled). Comment lines starting with **\#** and blank lines
in the exclusion file are ignored.

<!-- -->

**-r**  
Regular expression matching for exclusions. When specified alongside
**-e**, entries in the exclusion file are treated as extended regular
expressions (regcomp(3) / regexec(3)) instead of standard shell
wildcards/prefix matches using **fnmatch**(3).

<!-- -->

**-f *list_file***  
Reads paths and optional per-path tags to process from an external list
file, one per line. Blank lines and lines starting with **\#** are
ignored.

<!-- -->

**-i *initial_crc***  
Use *initial_crc* instead of 0 to initiaze CRC.

<!-- -->

**-l**  
Line-by-line mode. Computes the CRC sum by evaluating each line of a
text file individually rather than the raw binary stream of the entire
file. Using -l option makes crc calculate crc for every line and print
the sum of the CRC for every line. This feature will report identical
crc for files having the same lines even if the lines are in different
order within the file. If -w option is used along with -l, leading and
trailing white spaces, CR and LF will be ignored when calculating the
CRC.

<!-- -->

**-w**  
Ignore whitespace and newline differences. Triggers line-by-line
processing (requires **-l**) and strips leading/trailing spaces, tabs,
carriage returns (\r), and newlines (\n) before calculating individual
line checksums.

<!-- -->

**-o *output_file***  
Writes all program output to *output_file* instead of standard output.
If not specified, output goes to standard output (\`stdout\`).

<!-- -->

**-R**  
Recursive descend into directories specified on the command line or in
*list_file*. If a directory starts with '-', then regular files are
recursively skipped for the directory.

<!-- -->

**-t *tag***  
Applies the specified *tag* to all paths provided directly on the
command line. When running in verbose mode (**-v**), \`,tag=*tag*\` is
appended to the output line for each processed file or directory.

<!-- -->

**-v**  
Verbose mode. Prints file metadata (permissions, owner, group, month,
day, time, year) and file/directory paths alongside the calculated
CRC-32 checksum (and tags, if provided).

# CRCDIFF OPTIONS

**-c *critical_list***  
Directories/files listed in *critical_list* will be used to give L2
warnings for changes to such files.

<!-- -->

**-C**  
The -C option displays the checksum in the diff.

<!-- -->

**-i**  
CRC change without date change will be ignored and not reported. This
will also not report entries labelled as **changed**.

<!-- -->

**-d**  
The -d option ignores directory timestamp changes and **replaced**
entries for directories are omitted.

# EXCLUSION FILE FORMAT

The file specified via **-e** can contain paths or patterns. Each line
is evaluated as follows.

- **Exact Match:** Matches the exact path string.

- **Prefix Match:** Automatically matches subdirectories and files
  contained within an excluded directory path.

- **Pattern / Regex Match:** Uses system pattern matching (fnmatch on
  Unix, PathMatchSpecA on Windows) or standard regex when **-r** is
  passed.

# EXAMPLES

Run in verbose mode recursively with a command-line tag and redirect output:  
**crc -vR -t os -o os_crc.txt /etc**

<!-- -->

Exclude specific directories/patterns defined in an exclude file:  
**crc -R -e exclude.txt /var/log**

<!-- -->

Use regular expressions for advanced pattern exclusions:  
**crc -Rr -e exclude_regex.txt /home/user/project**

<!-- -->

Recurse and print just directory entries  
**crc -Rr -e exclude_regex.txt /usr/lib**

# NOTE

crcdiff(1), pkgdiff(1), portdiff(1) programs use a hash join, sometimes
called a hash-based lookup. Each program reads the second file into a
hash table keyed by the identifying field, then streams through the
first file doing one lookup per line. That replaces the old nested loop
over every pair of lines (O(n×m)) with roughly O(n+m) work. The same is
done in the opposite direction to find added entries.

The hash table details are the same in all three:  
Hash function: djb2 (h = h\*33 + c, starting at 5381).

Collision handling: open addressing with linear probing. The table size
is a power of two, at least twice the number of entries, so lookups use
a bit mask rather than a modulo.

Stored values: each slot holds an index into the array of lines rather
than a copy of the line, so the table stays small.

<!-- -->

The key differs per program:  
crcdiff: the filename, plus a second table keyed on the whole line
without ,tag=…. The first match by line number wins.

portdiff: the first word of the line, such as 22/tcp6.

pkgdiff: the package name plus architecture, plus a table keyed on the
whole line without install_time.

pkgdiff goes one step further. Each hash slot holds a chain of all
entries with the same key, in file order. It first pairs identical
lines, then pairs the leftovers one-to-one by popping from those chains.
That is how the multi-kernel case is handled.

# BUGS

Altough extremely unlikely, files with different data may still produce
the same crc value.

# COPYRIGHT

© 1993 Manvendra Bhangui

# SEE ALSO
cksum(1)
sum(1)
md5sum(1)
sha1sum
sha224sum
sha256sum
sha284sum
sha512sum
pkgdiff(1)
portdiff(1)
