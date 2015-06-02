The PHP side is relatively simple and barebones. There are three AJAX files than handle calls to the server:

* *sendscript.php*: This file takes information from the $_POST data and creates a new file, or overwrites an existing one, in the directory named after the user. It sets the permission bits then executes the file as that user, relaying back the output.
  * As very basic instructional validation, the script is initially run through a haskell program called “shellcheck” which checks for basic BASH problem spots. If it fails, rather than execute the file, it returns the errors with line information
* *getfilelist.php*: This file takes user information from $_POST data and passes back an array of files within their subdirectory
* *getscript.php*: This file takes a filename and user from $_POST and passes back the contents of the file.

In front of these files is a simple html form file (*index.php*) that uses jQuery to pass the form data to the scripts and alters the page when it gets a return. There is one function for each file

* To handle script execution, when the confirm button is clicked, jQuery intercepts that call and parses the form data, restricting filename to letters, numbers, spaces, and periods by replacing all others with empty before sending it off:
  * Regular expression: /[^a-z0-9\s.-]/gi