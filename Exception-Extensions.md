This package not only adds a [new set of Exceptions](https://github.com/figtree-php/exceptions/wiki/Available-Exceptions), but also adds a couple new abilities to them.

## Severity

All Exceptions are implementations of the interface `FigTree\Exceptions\Contracts\SevereExceptionInterface` which extends `Throwable`.

The reason it extends `Throwable` is to that these Exceptions can be caught just as easily as any other Throwable in a concrete way.

This interface also provides a way of associating an Exception with a PHP severity level (the `E_*` constants) to assist with logging. The concrete implementation for this can be found in the trait `FigTree\Exceptions\Concerns\HasSeverity`, which provides the mechanism for the method `getSeverity()`, which in turn returns the value of the property `$severity`.

## Exception Location

If you need to manually set the file and location of an Exception (such as needing the values retrieved from the `headers_sent()` function), the trait `FigTree\Exceptions\Concerns` provides the method `onFileLine(string $file, int $line)`. All Exceptions in this package use this trait.