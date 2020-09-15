## Cache controller

- Direct-mapped cache
- Write back
- Write allocate
- 128 bits / block
- 256 blocks -> Cache size 4 KiB
- 32 bit address
- valid, dirty bits / block

|Tag|Index|Block offset|byte offset|
|-|-|-|-|
|20 bits|8 bits|2 bits|2 bits|

### Cache<->Processor interface
### Cache<->Memory controller interface
### Finite-State machine of cache controller