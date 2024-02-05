This Go package provides custom error types and functions to handle various types of errors commonly encountered in web applications. 

### USAGE:
Developers can import this package into their Go applications and use these error functions to handle different types of errors.

Errors: This struct represents an error and includes fields for StatusCode, Code, and Reason.

1. InvalidParam(err []string) error: Generates an error for invalid parameters with a specific reason.

2. MissingParam(err []string) error: Generates an error for missing required parameters with a specific reason.

3. MissingHeaders(err []string) error: Generates an error for missing required headers with a specific reason.

4. InternalServerError(err error) error: Generates an error for internal server errors, these are generally database errors. It logs the error using a custom logger and sets the error reason accordingly.

5. ServiceCallError(err error) error: Generates an error for failures in external service calls. It logs the error and sets the error reason accordingly.

6. RowsAffectedError(err error) error: Generates an error for issues related to rows affected in a database operation. It logs the error and sets the error reason accordingly.

7. InvalidBody() error: Generates an error for invalid request bodies.

8. EntityNotFound(entity, id string) error: Generates an error for when a specific entity is not found, in a database operations.

9. UnMarshalError() error: Generates an error for failed data unmarshalling due to incorrect data format.