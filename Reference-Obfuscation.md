Radon has the ability to hide method invocations and field accessing via a dynamic call system using [invokedynamic](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/multiple-language-support.html#invokedynamic).

| Setting | Expected Value | Description |
| --- | --- | --- |
| hide_with_indy | Boolean | Determines if Radon should apply a heavy invokedynamic protection on method/field accessing (Warning: This slows code down significantly). |
| hide_with_fast_indy | Boolean | Determines if Radon apply a light invokedynamic protect on method invocations. |
