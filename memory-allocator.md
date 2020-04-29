
## Memory allocator

``` malloc ``` is implemented on top of memory map. 

The reason is 

1. Acquire always contigious memory.
2. Initialize always as 0.

Memory will be acquired per page unit.
When you allocate a page for a memory to store something, corresponding meta information is put on another page.
This is called Bin.

One Bin is capable of managing one page.

The struct is below.

```c
struct _Bin {
  uint32_t bin[8];
  Bin* next;
  size_t page_addr;
};

```

Think about uint32_t as bit array which holds 32bit. 
1Page(0x1000byte) can be represented as 32 * 8 = 256bit, that is why Bin holds an array of 32bit which holds 8 elements.  

32bit as uint32_t indicates row.  
8 indicates column on below matrix.  

```
-----bitmap-----:8d3c0000(8d3bf000-8d3bffff)
0b11111111111111111111111111111111
0b11111111111111111111111111111111
0b11111111111111111111111111111111
0b11111111111111111111111111111111
0b11111111111111111111111111111111
0b11111111111111111111111111111111
0b00000000000000000000011111111111
0b00000000000000000000000000000000
```

If some elements on a page is freed, the bit which corresponds to element of the bin will be set off.
Next time, when you allocate something, it always checks if Bin holds consequtive non-set elements on its bit array.
If it exceeds than the required size, it will lend you the range. 

One question is when you free, how does the bin knows the end of the original allocated data?
Obviously, ``` free ``` does not provide data size provided by ``` malloc ``` data.
To keep the length record, Bin will store the length of data just before the given memory.

For instance, if you allocate with malloc, and step back 1byte, you will know the byte that you have allocated. 

```c
uint8_t* mem01 = malloc(2);
uint8_t length = *(mem01 - 1); # should be 2.
```

Of course, you must keep it in your memory so as not to overwrite the memory which puts the length.
As long as you exceed the provided range of malloc, it will not give you the memory.
If you violate the rule, it will get in the way of what ``` free ``` does.

If you allocate more than 1 page. It ignores semi-allocated any pages, instead allocate with mmap.
These map will be connected of the bin's chain by its ```next``` field and its leftover might be used later on.
