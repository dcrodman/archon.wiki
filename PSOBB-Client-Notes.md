PSOBB Client 

## Server IP
The IP address is stored in client as 0x18 byte chunks (Little Endian), padded with zeros should allow any resolvable hostname.

Offset for version string: 


Offsets for version TethVer 1.25.10 (Vista_* and Psobb*)
```
0x56b8ec
0x56b904
0x56b930
0x56b94c
0x56b968
0x56b984
```

Offsets for version TethVer 1.25.13 (Psobb*)
```
0x56d70c
0x56d724
0x56d76c
0x56d788
0x56d7a4
```

Or (?) search for this string and the IPs are all relative to it: 
`db.psobb.cn`

## Encryption Keys

Blowfish parameters divided into 2 separate (LE) chunks. To locate in an exe, just look for the LE occurrence of the start and end of the P table (which is one entry) and the start and end of the S tables (which are the second entry)

Offsets for version TethVer 1.25.10: 
* 0x572E00 (72 bytes - the P entry)
* 0x571D00 (4096 bytes - the combined S boxes)

Offsets for version TethVer 1.25.13
* 0x574c2a (72 bytes - P entry)
* 0x573b2a (4096 bytes - the combined S boxes)