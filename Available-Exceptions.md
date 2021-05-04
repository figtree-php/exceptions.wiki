Exceptions are available within the `FigTree\Exceptions` namespace.

## Extended Native Exceptions

* [`BadFunctionCallException`](https://www.php.net/manual/en/class.badfunctioncallexception.php)
* [`BadMethodCallException`](https://www.php.net/manual/en/class.badmethodcallexception.php)
* [`DomainException`](https://www.php.net/manual/en/class.domainexception.php)
* [`Exception`](https://www.php.net/manual/en/class.exception.php)
* [`InvalidArgumentException`](https://www.php.net/manual/en/class.invalidargumentexception.php)
* [`LengthException`](https://www.php.net/manual/en/class.lengthexception.php)
* [`LogicException`](https://www.php.net/manual/en/class.logicexception.php)
* [`OutOfBoundsException`](https://www.php.net/manual/en/class.outofboundsexception.php)
* [`OutOfRangeException`](https://www.php.net/manual/en/class.exception.php)
* [`OverflowException`](https://www.php.net/manual/en/class.overflowexception.php)
* [`RangeException`](https://www.php.net/manual/en/class.rangeexception.php)
* [`RuntimeException`](https://www.php.net/manual/en/class.exception.php)
* [`UnexpectedValueException`](https://www.php.net/manual/en/class.exception.php)

## New Exceptions

### `HeadersSentException`

Exception thrown when headers have already been sent when attempting to emit HTTP content.

### `InvalidClassException`

Exception thrown when a class does not exist.

### `InvalidDirectoryException`

Exception thrown when a path is expected to be a directory but is not a directory.

### `InvalidFileException`

Exception thrown when a path is expected to be a file but is not a file.

### `InvalidPathException`

Exception thrown when a path does not exist.

### `OutputSentException`

Exception thrown when output has already been sent when attempting to emit an HTTP header.

### `UnexpectedTypeException`

Exception thrown when a value is not of an expected type.

### `UnreadablePathException`

Exception thrown when a path is not readable.