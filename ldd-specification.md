LDD specification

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

## Approach to incremental linking

LDD will provide functionality of incremental linking. 

Incremental linking is one way of computation where you links some object files without waiting all of arrivals of object files which are supposed to be linked.
The downside of this is if you link two entities which are on different sections, then you are not allowed to insert any additional sections or increase the size of the section unless it lets its virtual address size be.
In other words, the only entities which can be linked together on the stage is the ones on a same section. These exclude reference to symbols of dynamic load library, static data reference such as lea on .text section.
This restriction lets linking slower. To allow links between two sections, you need to make sure following 2.

1. The one which is referred comes first(The virtual address needs to be smaller than the one which refers this).  
2. The referred section is not going to be added anymore on every subsequent linking processes. 
3. There is no section between the referred and the one which refer.

For instance, you have a data section which are supposed to be referred from a lot of function on .text section.

## optional header

### Export Directory

### Import Directory

### Exception Directory

.xdata (Exception Information)

### Base Relocation Directory

.pdata
