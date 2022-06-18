## Quick Start 
Usage: `java -jar radon.jar --config example-config.yml`  
Help: `java -jar radon.jar --help`

## Example Configuration
```yaml
# Input
input: "Counter.jar"

# Output
output: "Counter-OBF.jar"

# Classpath to build class hierarchy from
# Note: if you're on Java 9 or higher, the Java API classes are located in the "jmod" files
libraries:
  - "C:/Program Files/Java/jre1.8.0/lib/rt.jar"
  - "C:/Program Files/Java/jre1.8.0/lib/jce.jar"

# Encrypt string constants
string_encryption:
  # Compute decryption keys based on the context of the decryption call
  # Note: slows down runtime
  check_context: true

  # Pool strings into field
  pool_strings: true

# Level of compression to use on the output JAR
compression_level: 9

# Name generation dictionary to use (custom)
dictionary: "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"

# Initial string length for randomly generated strings
randomized_string_length: 4

# Exclusions to mask certain classes or their members from being tampered with
exclusions:
  # Reference obfuscate classes with names only match the regex pattern "me/itzsomebody/counter.*"
  - "!string_encryption: me/itzsomebody/counter.*"

  # Exclude library classes which match the regex pattern "org/objectweb/asm.*" from being obfuscated
  - "string_encryption: org/objectweb/asm.*"
```
