# Web service
To update the grades from an external system, a web service is needed. This web service must include the function `mod_assignexternal_update_grade`.

## Request
The external system sends an HTTP-POST-Request to the RESTful web service.

### URL
To call the web service you need the security token from Moodle (see https://docs.moodle.org/403/en/Web_services).
`https://YOURMOODLE.TLD/webservice/rest/server.php/?wstoken=TOKEN&wsfunction='mod_assignexternal_update_grade`

### Data
The external system sends the data as a JSON-object in the body of the POST-request.

#### assignment_name: String
The assignment_name is used to search for the external assignment in Moodle. If no assignment is found a warning message is shown.

#### user_name: String
The user_name is used to search for the Moodle user. If no user with this username is found, a warning message is shown.

#### points: Floating point
The points the user has achieved for this assignment.

#### max: Floating point
The maximum number of points that can be achieved.

#### feedback: String
The feedback from the external assignment in HTML-code. You **must** [URL Encode](https://www.w3schools.com/tags/ref_urlencode.ASP) the feedback.

## Response
Unless an internal server error occurs the webservice always responds with HTTP-Statuscode 200.

Warning messages will be included in the response as a JSON-array.