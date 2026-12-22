API Test Cases – Restful Booker

Project Overview

Project: Restful Booker API Testing
Tool: Postman
API Documentation: https://restful-booker.herokuapp.com/apidoc/index.html
Testing Type: Manual API Testing

Test Case: TC_API_001

Title: Verify API Health Check

HTTP Method: GET

Endpoint: /ping

Request URL: https://restful-booker.herokuapp.com/ping

Preconditions:

API endpoint is accessible.

Postman is installed.

Test Steps:

Open Postman.

Create a new GET request.

Enter the endpoint URL.

Click Send.

Verify the response status code and body.

Expected Result:

Status Code: 201 Created

Response Body: Created

Test Type: Positive
Priority: High

Test Execution

Actual Result: To be completed after execution.

Status: Not Executed

Notes: Three automated assertions are configured in Postman to verify the status code, response body and response time.