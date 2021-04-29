Exceptions are available within the `FigTree\Exceptions` namespace.

## Exception Classes

### `Exception`

General purpose Exception class.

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