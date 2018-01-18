# API Request:
### 1. Request options: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE']
### 2. Content-Type: "application/json"
All request needs to be a json request. All data payload should be raw with a json formatted text<br/>
Example: {"email": "abc@dec.com", "password": "PASSWORD"}
### 3. Routing
All request send to http://app.eiz.com.au/api/auth/<br/>
     For basic auth, register and login function:<br/>
                        http://app.eiz.com.au/api/auth/{method}<br/>
     For other request:<br/>
                        http://app.eiz.com.au/api/auth/{pluginName}/{methodName}/[{parameter}]<br/>
### 4. Query can be used for extra parameter<br/>
Example: http://app.eiz.com.au/api/auth/Orders/getOrders?page=1&status=hold

# API Response:
## 1. All status acknowledge represent in response status code
For a reference: [Click for reference](https://httpstatuses.com/)
## 2. Response format:
### 2xx Success:
`{
"data":{***Response data****}
}`
### 4xx Error:
`{"message": Error Message, "errors": array of detailed errors, "status_code": Response error status code}`
