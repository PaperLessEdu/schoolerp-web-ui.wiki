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
