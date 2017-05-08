## Patching out functions

For example, printf could be a pretty expensive function to symbolically execute, but doesn't actually affect the program. You can use a manticore hook to effectively patch it out.

```
@m.hook(first_instruction_of_printf)
def patch_printf(state):
  state.cpu.PC = address_of_printf_ret
  # state.cpu.RAX = some_return_value (if you also care about the function's return value (maybe strlen?), just set the appropriate register to it!)
```

## Abandoning irrelevant states

The `state.abandon()` API is really useful for making an analysis run faster. If you know that you aren't interested in certain code paths, hook on them, and simply just call `state.abandon()`.
