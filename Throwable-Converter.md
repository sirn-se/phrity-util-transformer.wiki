## Introduction

The `ThrowableConverter` converts a Throwable Object to Array, Object or String.

## Type conversion examples

If type is not specified, the converter return an Object.

```php
$runtimeException = new RuntimeException("My error");
```

| Input | Type: Array | Type: Object | Type: String |
|-|-|-|-|
| `$runtimeException` | `[type: "RuntimeException", …]` |  `{$type: "RuntimeException", …}` | `"My error"` |

## Fields when type is Array or Object

```
type: Exception class
message: Error message
code: Error code
file: File name where thrown
line: File line number where thrown
trace: Backtrace
previous: Previous Throwable or null
```