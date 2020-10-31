## Cache controller (Data)

### Data cache
- 2-way set-associative cache
- Virtual index, physical tag
- Write back
- Write allocate
- LRU replacement
- 128 bits / block
- 16 bytes * 128 blocks * 2 way -> Cache size 4 KiB
- valid, dirty bits / block

### TLB
- Full-associative cache
- 32 entries
- Hardware page table walk

|Tag|Index|Block offset|byte offset|
|-|-|-|-|
|20 bits|8 bits|2 bits|2 bits|

### Cache<->Processor interface
### Cache<->Memory controller interface
### Finite-State machine of cache controller (excluding hardware page table walk)
![cache_controller_state_transition_diagram](https://user-images.githubusercontent.com/36282396/93281669-851dbe80-f807-11ea-9f48-4b40ff08cb82.png)

