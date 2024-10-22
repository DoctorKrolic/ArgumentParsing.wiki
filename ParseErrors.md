If any errors occured during argument parsing an erroneous `ParseResult<T>` is returned. It doesn't contain `Options` object, but contains non-`null` `Errors` collection. The library is designed to be resilient to any kind of input (with the exception of `null` or in any other way invalid input collection itself), so any combination of input `string`s must produce a `ParseResult<T>` and not fail with an exception. All error-related functionality lives in `ArgumentParsing.Results.Errors` namespace.

### ParseErrorCollection

The `Errors` property of a `ParseResult<T>` is of type `ParseErrorCollection`. This type represents a read-only collection of `ParseError`s and is meant to be constructed only by the generated argument parser method. Given the nature of source generators, the way to construct this type has to be accessible to user's code, but that entry point is hidden from the IntelliSense and is not considered a part of public API. The library reserves the rights to change how the errors collection is constructed for any release without notice in the changelog.

### ParseError

The base abstract class for all possible errors is `ParseError`. It has `GetMessage()` method, which constructs a final error message with all the details about an error. This message is meant to be shown to the end user. `ExecuteDefaults` implementation for the error scenario shows a help screen with errors section, in which it lists all error messages obtained through this `GetMessage()` method. Other than that, `ParseError` doesn't provide any additional functionality besides value-like equality and good implementation of `GetHashCode()`.

Each parse error has its own dedicated type. These error types are all well-known and used by the generator. Arbitrary extending this error set is not supported.

All error types are public (thus can be used with `is` check if desired). Each error exposes all the details about itself, e.g. `UnknownOptionError` exposes `OptionName` and `ContainingArgument`, in which it was encountered. These details are obviously different for different errors and are used to construct a final error message with `GetMessage()` method.