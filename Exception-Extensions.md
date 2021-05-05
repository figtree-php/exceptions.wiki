This package not only adds a [new set of Exceptions](https://github.com/figtree-php/exceptions/wiki/Available-Exceptions), but also adds a couple new abilities to them.

## Severity

All Exceptions are implementations of the interface `FigTree\Exceptions\Contracts\SevereExceptionInterface` which extends `Throwable`.

The reason it extends `Throwable` is to that these Exceptions can be caught just as easily as any other Throwable in a concrete way.

This interface also provides a way of associating an Exception with a PHP severity level (the `E_*` constants) to assist with logging. The concrete implementation for this can be found in the trait `FigTree\Exceptions\Concerns\HasSeverity`, which provides the mechanism for the method `getSeverity()`, which in turn returns the value of the property `$severity`.

## Exception Location

The interface `FigTree\Exceptions\Contracts\LocatableExceptionInterface` is used by all Exceptions in this package to provide the method `setLocation(string $file, int $line)` to set the file and line properties manually. This returns the modified Exception with the new file and line settings.

This is useful for cases such as debugging errors detected by [`headers_sent()`](https://www.php.net/manual/en/function.headers-sent).