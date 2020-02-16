
## Section Comparison

Comparison and Difference between SectionHeader(ELF) and ImageSectionHeader(PE).  
The biggest and most notable one is the PE shdr is mandate to be loaded, otherwise shdr on elf is not necessarily.
This is because program header on elf which is loaded by dynamic loader on elf points directly data or code on section, while, ImageOptionalHeader on PE will point to offset of section header.
To put it simple, the one that elf does gets loading process faster, but it requires to add some information on program header as the field of section header does not effect on dynamic loading process.

||elf|coff|

|elf(shdr)|elf(phdr)|PE(coff)|operation|
|---|---|---|---|
|sh_name||Name||
|sh_type|p_type|Characteristics|only fixed type should be program header|
|sh_flags|p_flags|Characteristics|sections which has same flags should be aggregated|
|sh_addr|p_vaddr(p_paddr)|VirtualAddress|set before relocation|
|sh_offset|p_offset|PointerToRawData|converted on emit output file from original pointer|
|sh_size|p_filesz|SizeOfRawData|Needs to be summed up|
||p_memsz|VirtualSize|Loader will allocate this size|
|sh_link|||
|sh_info||PointerToRelocations|
|sh_addralign|p_align|Characteristics|
|sh_entsize||

## Loader Specification

## Symbol table specification
|elf|coff|
|---|---|
|st_name||
|st_info||
|st_other||
|st_shndx||
|st_value||
|st_size||

## relocation comparison

||elf|coff|
|---|---|---|
|static linking|gathered on .rela.text section|each section may contain relocation information|

Static linking

|elf|coff|role|
|---|---|---|
|r_offset|VirtualAddress|Offset from section head|
|r_info|SymbolTableIndex|Relocation needs a name to be resolved. This symbol table entry provides this|
|r_info|Type||
|r_addend||


ObjectChain -> SectionChain

