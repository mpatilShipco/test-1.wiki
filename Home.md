Register API :

![](D:\Mayur\Daily\DCT\Node-Practice\JWT-Project-1\Register-Api.PNG)

Login API : 

![](D:\Mayur\Daily\DCT\Node-Practice\JWT-Project-1\Login-Api.PNG)


Register :
POST /api/auth/register
URL - http://localhost:3000/api/auth/register
Parameters - 
{
	"username" : "mpatil",
    "password" :"wwa"
}
Response -
{
    "message": "registered successfully",
    "admin": true
}





Login :
POST /api/auth/login
URL - http://localhost:3000/api/auth/login
Parameters - 
{
	"username" : "mpatil",
    "password" :"wwa"
}
Response -
{
    "message": "logged in successfully",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZWNlMDVjMGZmMmJmMzE4NjhkNTNiOGQiLCJ1c2VybmFtZSI6Im1wYXRpbCIsImFkbWluIjp0cnVlLCJpYXQiOjE1OTA1NjA1NTgsImV4cCI6MTU5MTE2NTM1OCwiaXNzIjoidmVsb3BlcnQuY29tIiwic3ViIjoidXNlckluZm8ifQ.Qe38xL5ZmKqQoxG-GxP1LFIboMDt4aFvVG9p031dsU4"
}


Check :
GET /api/auth/check or GET /api/auth/check?token={token}
URL - http://localhost:3000/api/auth/check?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZWNlMDVjMGZmMmJmMzE4NjhkNTNiOGQiLCJ1c2VybmFtZSI6Im1wYXRpbCIsImFkbWluIjp0cnVlLCJpYXQiOjE1OTA1NjA1NTgsImV4cCI6MTU5MTE2NTM1OCwiaXNzIjoidmVsb3BlcnQuY29tIiwic3ViIjoidXNlckluZm8ifQ.Qe38xL5ZmKqQoxG-GxP1LFIboMDt4aFvVG9p031dsU4
Response - 
{"success":true,"info":{"_id":"5ece05c0ff2bf31868d53b8d","username":"mpatil","admin":true,"iat":1590560558,"exp":1591165358,"iss":"velopert.com","sub":"userInfo"}}

