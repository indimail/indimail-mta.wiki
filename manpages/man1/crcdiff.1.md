# NAME

crc - checksum files

crcdiff - compare two crc lists and report the difference

# SYNOPSYS

crc file ...

crcdiff crclist1 crclist2

# DESCRIPTION

For each file, **crc** calculates and prints a 32-bit CRC, the byte
count, and the file name. It is typically used to validate files
transferred between different systems, and is useful in detecting subtle
disk corruption. **crc** uses a checksum compatible with the DOS version
of **crc**, the 32 bit CRC used by PKZIP version 0.9, as well as the
"crc" command in ZCOMM and Professional-YAM (high reliability
communications programs).

The 32-bit CRC used is the frame check sequence in ADCCP (ANSI X3.66,
also known as FIPS PUB 71 and FED-STD-1003, the U.S. version of CCITT's
X.25 link-level protocol).

**crcdiff** compares two crc lists and reports the differences. report:
corrupt - crc changed w/o date change replaced - crc + date changed
perm - permissions changed own/grp - owner or group changed removed -
added - Print the info for the new file except for deleted.

To generate crclist you can use

     find / -print | sort | xargs crc -v > crc_file

to generate a crc list. Assume that no files have tabs or spaces in the
name.

# BUGS

Altough extremely unlikely, files with different data may still produce
the same crc value.

# SEE ALSO
sum(1)
md5sum(1)
