# Return / Error handling
* int res for the result of the function (most of the times not needed as return xyz can be used)
* int rc for catching the result of a function
* no enforcement of single return
* if a function that allocates a buffer on behalf of a caller fails then the caller does not need to free the memory
(--> see rsa_generate_private_key in openssh).
* use a tmp variable to malloc to when buffer of caller has to be filled --> nicer code, easy cleanup

## Return conventions
### Functions producing no error
lorem ipsum
### Functions producing errors
lorem ipsum
## Error handling
lorem ipsum

# Logging
lorem ipsum

# malloc / free responsibility
* the function that provides the buffer is responsible to free it
