**School Profile Module**
1. Create school branches

Table Name: **school_branches**

Method: POST</br>
<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>school_branch_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>branchName</td>
    <td></td>
  </tr>
  <tr>
    <td>address</td>
    <td></td>
  </tr>
  <tr>
    <td>pincode</td>
    <td></td>
  </tr>
  <tr>
    <td>phoneNo</td>
    <td></td>
  </tr>
  <tr>
    <td>emailId</td>
    <td></td>
  </tr>
</table>
</body>
</html>

Request Payload




{
    "branchName": "Pune",
    "address": "Pune",	
    "pincode": "415109",	
    "phoneNo": "8793448868",	
    "emailId": "abc@gmail.com"
}

***

2. School Profile

Table Name: **school_profile**

Method: POST

<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>school_profile_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>schoolName</td>
    <td></td>
  </tr>
  <tr>
    <td>websiteUrl</td>
    <td></td>
  </tr>
  <tr>
    <td>establishYear</td>
    <td></td>
  </tr>
  <tr>
    <td>directorName</td>
    <td></td>
  </tr>
</table>
</body>
</html>

Request Payload

{
	"schoolName": "Star English Medium School",
	"websiteUrl": "www.star.org",
	"establishYear": "2017-2018",
	"directorName": "Sagar Atole"
}


***

curl -X POST \
  http://localhost:9090/schoolProfile \
  -H 'Cache-Control: no-cache' \
  -H 'Content-Type: application/json' \
  -H 'Postman-Token: e5992733-3643-41f3-a378-3fd879d2a933' \
  -d '{
	"branch_name":"alandi2" ,
	"address":"near alandi temple",
	"pincode":"415311",
	"phone_no":"9403546565",
	"emailid":"alandimit@mit.com"}'


get all school profile 
http://localhost:9090/schoolProfile

http://localhost:9090/schoolProfile/18
