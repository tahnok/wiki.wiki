Lots of different parameters for CRCs


A good overview of CRCs: http://users.ece.cmu.edu/~koopman/pubs/KoopmanCRCWebinar9May2012.pdf


Some polynomials: https://en.wikipedia.org/wiki/Cyclic_redundancy_check

Generating C code with https://pycrc.org/

## CRC-8

I want to use "autostar" aka

`(0x97; 0x12f) <=> (0xf4; 0x1e9) {119,119,3,3} | gold | (*op) C2; CRC-8-AUTOSAR; CRC-8F/4.2 ("457")`

`width=8 poly=0x2f init=0xff refin=false refout=false xorout=0xff check=0xdf residue=0x42 name="CRC-8/AUTOSAR"`

```
#note this is wrong, there's no xor in or init
python3 pycrc.py --width 8 --poly 0x2F --reflect-in False --xor-in 0x00 --reflect-out False --xor-out 0x00 --algorithm table-driven --generate h -o crc.h
python3 pycrc.py --width 8 --poly 0x2F --reflect-in False --xor-in 0x00 --reflect-out False --xor-out 0x00 --algorithm table-driven --generate c -o crc.c
```
## Links

https://users.ece.cmu.edu/~koopman/crc/crc8.html

