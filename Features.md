| Transformation | Short Desc. | Initial Effectiveness | Resisting RE Effectiveness | Performance Overhead | File Size Overhead |
| --- | --- | --- | --- | --- | --- |
| String Encryption | Encrypts string constants. | High. | Low. | Medium to low. | High to low. |
| Flow Obfuscation | Obscures control flow logic. | High. | Medium. | Medium to low. | High to medium. |
| Reference Obfuscation | Hides method invocations / field accessing. | High. | Medium. | High to low. | High to medium. |
| Number Obfuscation | Splits numerical constants into arithmetic / bitwise operations. | High. | Low. | High to low. | High to medium. |
| Anti-Tamper | Encrypts string constants using a special algorithm. | High. | Medium. | High to medium. | High to medium. |
| Virtualizer | Converts Java bytecode into custom instruction set. | Very High. | High. | High. | High to medium. |
| Resource Renamer | Renames resources. | Low. | Nonexistent. | None. | Low. |
| Packer | Packs all JAR entries into a single stub. | Low. | Nonexistent. | Low. | Usually none, tends to reduces size. |
| Hide Code | Applies synthetic / bridge access flags to classes and its members. | Low. | Nonexistent. | None. | None. |
| Expiration | Injects expiration code into the program. | Medium. | Low. | Low. | Low. |
| Watermark | Injects a ciphered message into the bytecode for identification. | N/A | N/A | Low. | Low. |
| Optimizer | Optimizes the bytecode. | N/A | N/A | N/A | N/A |
| Shrinker | Shrinks the size of the classfile. | N/A | N/A | N/A | N/A |
| Member Shuffler | Shrinks the size of the classfile. | None. | None. | None. | None. |
| Renamer | Shrinks the size of the classfile. | High. | Medium to low. | None. | High to low depending on length of name. |
| Trash Classes | Adds fake classes to the output to hide the legitimate classes. | Medium. | Medium. | None. | High to low depending on the number of classes. |
