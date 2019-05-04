Radon implements control flow obfuscation mainly through insertion of bogus code which is never executed.

| Setting | Expected Value | Description |
| --- | --- | --- |
| replace_goto | Boolean | Determines if Radon should replace GOTO instructions with semantically equivalent but slightly modified bytecode. |
| insert_bogus_switch_jumps | Boolean | Determines if Radon should insert bogus switches into the bytecode. |
| insert_bogus_jumps | Boolean | Determines if Radon should insert bogus jumps into the bytecode. |
| split_blocks | Boolean | Determines if Radon should split and rearrange method bodies. |
| fake_catch_blocks | Boolean | Determines if Radon should wrap random instructions with false try-catch blocks (Warning: this bloats code by a lot). |
| mutilate_null_check | Boolean | Determines if Radon should replace null check conditionals with handled trapping of NullPointerException (Broken). |
| combine_try_with_catch | Boolean | Determines if Radon should combine try blocks into their handlers (Broken). |
