LD specification

## Relocation for coff object format file

Address resolver will be worked on following 3 stage.
1. Resolved by symbols on a same file.
   If the symbol table entry for the relocation entry has type(StorageClass == 3), then it means the symbols will be resolved by another symbol on the same object file.

2. Resolved by symbols on different files which was provided.
   If the symbol table has type(StorageClass == 2), then it means the address which is used for computation of relocation
will be determined by one of symbols on an external object file.

3. Resolved by symbols on dynamic load library.
   If 1 or 2 could not find any proper symbols, then it is checked by the list of export symbols on dynamic load libraries.
In fact, you do not need to provide a .dll or .lib file which contains all export symbols as long as you have lists of externally provided API tagged with the dll name.
You can provide a sqlite database which contains table named as dll name and its record named as symbol name.

Quite often, a compiler generates relative call (such as 0xe8 .. on x86) keeping the address to be called blank. 
On the other hand, Import Address Table is provided as just as address. 
They mean you need to prepare a buffer area where the call will be jumped and contains instruction which reads the value of IAT provided by a loader and jumps it (do not need to call as you do not need to come back to the point).
The section which contains the buffer code area is called .plt section and it is stubbed just before .idata section where IAT resides. 
Specifically, .plt section contains list of absolute jump instruction ; (0xff 0x25 subsequent 4bytes).
Each instruction which aims to call export function on external dll passes through it.

## optional header

### Export Directory

### Import Directory

### Exception Directory

.xdata (Exception Information)

### Base Relocation Directory

.pdata
