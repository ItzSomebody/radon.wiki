Radon current has 4 built-in dictionaries used to generate strings.

| Dictionary Name | Description |
| --- | --- |
| spaces | Generates strings using characters from \u2000 to \u2000f. |
| unrecognized | Generates strings using characters the JVM doesn't recognize. |
| alphanumeric | Generates strings using characters A-Z, a-z, and 0-9. |
| random_unicode | Generates strings using random characters from \u2000 to \uffff. |

Custom character dictionaries are supported by putting the charset as the dictionary in the config.
