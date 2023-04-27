GET: Is used to retrieve a resource from the server, such as a webpage, image or file.
It appends the request parameters to the URL and can be cached by the browser.
GET requests should not be used to submit sensitive data, such as passwords, as the data is visible in the URL.

POST: This method is used to submit data to the server such as form data or JSON payloads. It sends the data in the request body and can be used for creating or updating resources on the server. POST request can not be cached and the data is not visible in the URL.

DELETE: this method is used to delete a resource on the server. It is typically used to remove data that is no longer needed, such as a record in a database. DELETE requests should be used with caution, as they permanently delete the resource and cannot be undone.