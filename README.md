# OoO-processor-model
A C++ model of an OoO Processor

The goal here is to create a behavioural model of an OoO processor, maybe implementing part of the RV32/RV64 base integer ISA. 
### TODO
- it'd be good to still keep track of clock cycles as instructions are executed, in order to characterise the performance of the model.
- it might also be good to write asm and strip out the parts of the ELF that correspond to the user code (like is done in my cpu-run-env repo) and actually run these instructions through the model. The model would read in the instrs and then allocate them to the resource units in the system the same way a real OoO would.
- can also provide hexdumps of memory sections alongside the p-reg and a-reg hexdumps. Include ability to single-step, free-run, modify memory on the fly etc...

### Implementation Thoughts
- decouple the chosen ISA from the implementation of the midcore onwards, since I might choose some dummy ISA to begin with but would like to leave it open to implement a more official ISA later on...
- instructions are each represented as an object, containing a field called 'numCycles', indicating how many cycles each instruction is expected to take, for example:
  - an add instruction would take 1 clock cycle in the execute phase
  - a mul instruction would take 5 clock cycles in the execute phase
  - a load instruction would take a variable number depending on whether we get a cache hit/miss etc
- each iteration of the main loop corresponds to a clock cycle
- each functional unit would be its own object including various fields and methods that allow it to execute its function. Instructions would get allocated to the relevant functional unit (perhaps the FUs contain a buffer queue for pending instructions), and the 'numCycle' field for each instruction that is currently being handled by the corresponding FU gets decremented each iteration of the main loop and upon reaching 0 is complete and becomes ready to be retired.
- include a YAML config that is parsed at the very beginning to configure the processor model in a certain way -> num functional units, branch prediction strategy, implementation of multiplication/division algorithm etc...
