Lots of different parameters for CRCs


A good overview of CRCs: http://users.ece.cmu.edu/~koopman/pubs/KoopmanCRCWebinar9May2012.pdf


Some polynomials: https://en.wikipedia.org/wiki/Cyclic_redundancy_check

Generating C code with https://pycrc.org/

Check implies taking the crc of the string '123456789'

## CRC-8

I want to use "CRC-8" aka `0x07` aka `CRC-8-CCITT`

 - Poly	0x07
 - Reflect In	False
 - XOR In	0x00
 - Reflect Out	False
 - XOR Out	0x00
 - Check	0xf4

### C

```
python3 pycrc.py --model crc-8 --algorithm table-driven --generate c -o output/crc.c
```

https://pycrc.org/index.html

### Python

Can use https://github.com/niccokunzmann/crc8

or https://pypi.org/project/crccheck/

## Links

https://users.ece.cmu.edu/~koopman/crc/crc8.html

