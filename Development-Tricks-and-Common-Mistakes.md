
## Web Development Tricks

### Attaching Variables to the Window

TODO

### Console Logs

TODO

## List of Common Errors and their Solutions:

### Unexpected token <

The entire error text is as follows:

    Uncaught SyntaxError: Unexpected token <            {file_name}

where {file_name} is the name of the file that generated the error.

#### Source

The source of this error is almost always that the server has failed to find a file or package requested by the client. Failing to find a file would normally trigger a 404: Not Found error to be sent to the client, but instead WVC returns the index.html file. This is because requests that generate 404 errors are usually attempts to directly navigation to a URL handled by the client-side router, and require that the index.html file be sent to the browser in order for the WVC client to handle navigation. Unfortunately, sending the index.html file to an actual file request causes the browser to parse it, which immediately throws an "Unexpected toke <" error when the first HTML element is reached.

#### Solution

The file that generated the error is the file the server failed to file. This can be verified by clicking on {file_name} within the error statement to view the file within the  **Chrome** development tools' sources tab. The file's contents will be exactly the same as those of index.html if it is the cause of the problem. The reason the server failed to find the file/package is either a malformed import statement with either an incorrect filename or path, or that the desired file/package has not been properly registered with SystemJS. It is usually easy to tell which issue is problem based on the file that is being imported.
 