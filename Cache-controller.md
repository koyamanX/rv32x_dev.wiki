## Cache controller (Data)

### Data cache
- 2-way set-associative cache
- Virtual index, physical tag
- Write back
- Write allocate
- LRU replacement
- 128 bits / block
- 16 bytes * 256 blocks * 2 way -> Cache size 8 KiB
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
![cache_controller_state_transition_diagram](./assets/dcache_unit_state_transition_diagram.png)


