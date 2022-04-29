## Events
### Instrumented Events

These events are implemented here:
[SLAMP hooks](https://github.com/PrincetonUniversity/cpf/tree/master/liberty/lib/SLAMP/SLAMPlib/hooks)

- Context Events

``` cpp
// program events
void SLAMP_init(uint32_t fn_id, uint32_t loop_id); // initalize the profiler
void SLAMP_fini(const char* filename); // finalize the profiler, dump to file
void SLAMP_main_entry(uint32_t argc, char** argv, char** env); // enter the main function

// loop events
void SLAMP_loop_invocation(); // start of loop invoation
void SLAMP_loop_iteration(); // start of loop iteration
void SLAMP_loop_exit(); // exit of the loop

// function events: these two surround a function call
void SLAMP_push(const uint32_t instr); // push the context (calling function)
void SLAMP_pop(); // exit the context
```

- Allocation Events

``` cpp
void SLAMP_allocated(uint64_t addr);
void SLAMP_init_global_vars(uint64_t addr, size_t size); // initialize global function: allocate shadow memory
static void* SLAMP_malloc_hook(size_t size, const void *caller); // replace malloc
static void SLAMP_free_hook(void *ptr, const void *caller); // replace free
```

- Access Events

``` cpp
// load and stores in the targeted loop
void SLAMP_load[1/2/4/8](uint32_t instr, const uint64_t addr, const uint32_t bare_instr, uint64_t value);
void SLAMP_loadn(uint32_t instr, const uint64_t addr, const uint32_t bare_instr, size_t n);
void SLAMP_store[1/2/4/8](uint32_t instr, const uint64_t addr);
void SLAMP_storen(uint32_t instr, const uint64_t addr, size_t n);

// load and stores outside of the targeted loop
void SLAMP_load[1/2/4/8]_ext(const uint64_t addr, const uint32_t bare_instr, uint64_t value);
void SLAMP_loadn_ext(const uint64_t addr, const uint32_t bare_instr, size_t n);
void SLAMP_store[1/2/4/8]_ext(const uint64_t addr, const uint64_t bare_inst);
void SLAMP_storen_ext(const uint64_t addr, const uint64_t bare_inst, size_t n);
```

### High-Level Events

- Dependence Events

``` cpp
// A dependence is observed
uint32_t log(TS ts, const uint32_t dst_instr, TS* pts, const uint32_t bare_inst, uint64_t addr, uint64_t value, uint8_t size);
```

## External Function Handling

[Handled external library functions](https://github.com/PrincetonUniversity/cpf/blob/master/liberty/lib/SLAMP/SLAMPlib/hooks/slamp_ext_hooks.cpp)

