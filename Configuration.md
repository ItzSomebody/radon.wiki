The configuration is a [YAML](https://yaml.org/spec/1.2/spec.html)-formatted document which provides the details necessary for Radon to correctly process the program (hopefully).

**Note:** a major difference between the Radon 1.x.x transition to Radon 2.0.0 is that Radon 2.0.0 does not enforce type-checking and null-checking as strictly as Radon 1.x.x does. This means you are expected to setup your configuration correctly by actually reading this page.

For the top level of the configuration, the following keys are seen as valid:

| Setting | Expected Value | Description |
| --- | --- | --- |
| input | String | The input JAR Radon will read from. (Required) |
| output | String | The output JAR Radon will write the results to. (Required) |
| libraries | List of Strings | The full classpath the input uses. (Almost always required) |
| exclusions | List of Strings as regex patterns | The class exclusions/inclusions Radon takes into consideration before tampering with classes. |
| string_encryption | Map | Determines how Radon will encrypt string constants. |
| flow_obfuscation | Map | Determines how Radon will attempt to obscure the control flow. |
| reference_obfuscation | Map | Determines how Radon will attempt to hide method invocations and field getters/setters. |
| number_obfuscation | Map | Determines how Radon will obscure numeral constants. |
| anti_tamper | String | Determines how Radon will apply integrity-checking of the program. |
| virtualizer | String | Determines how Radon will virtualize the Java bytecode. |
| resource_encryption | Boolean | Determines if Radon should encrypt resources. |
| resource_renamer | Boolean | Determines if Radon should rename resources. |
| hide_code | Map | Determines how Radon will apply synthetic/bridge flags. |
| expiration | Map | Determines how Radon will apply expiration-checking of the program. |
| watermark | Map | Determines the code Radon will embed in the program as a watermark. |
| optimizer | Map | Determines the strategies Radon will use to optimize the program. |
| shrinker | Map | Determines the strategies Radon will use to shrink the program in size. |
| member_shuffler | Boolean | Determines if Radon should randomize the order of fields/methods. |
| renamer | Map | Determines how Radon will rename classes/methods/fields. |
| dictionary | String | Determines the dictionary Radon will use for its random string generation. |
| randomized_string_length | Integer | Determines the length the random strings Radon generates. |
| compression_level | Integer | Determines the zip compression level Radon will use when writing the output. |
| verify | Boolean | Determines if Radon should quickly verify classes it outputs before finishing up. |
| trash_classes | Integer | Determines how many nonsensical classes Radon should embed. |