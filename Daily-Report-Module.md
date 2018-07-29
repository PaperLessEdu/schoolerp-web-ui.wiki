Daily Checklist (Add/Edit/Delete/List)


Table Name: **daily_checklist**

Method: POST</br>
<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>standard_id</td>
    <td>Foreign key to standard table</td>
  </tr>
  <tr>
    <td>name</td>
    <td>Name of the checklist</td>
  </tr>
</table>

<table>
  <tr>
    <th>id</th>
    <th>standard_id</th>
    <th>name</th>
  </tr>
  <tr>
    <td>1</td>
    <td>21</td>
    <td>Marathi</td>
  </tr>
  <tr>
    <td>2</td>
    <td>21</td>
    <td>English</td>
  </tr>
  <tr>
    <td>3</td>
    <td>21</td>
    <td>Nail Cutting</td>
  </tr>
  <tr>
    <td>4</td>
    <td>21</td>
    <td>Hair Cutting</td>
  </tr>
</table>
</body>
</html>

**POST Request**:

Method: POST <br>
API: /checklist <br>
Request Body: 
{
  "name": "Homework",
  "standard_id": 21
}

**GET All checklist API**:

Method: GET <br>
API: /checklist <br>
Response: <br>
[{
		"id": 1,
                "standard_id": 21,
		"name": "Marathi"
	},
{
		"id": 2,
                "standard_id": 21,
		"name": "English"
	},
	{
		"id": 3,
                "standard_id": 21,
		"name": "Hair Cutting"
	}, {
		"id": 4,
                "standard_id": 21,
		"name": "Nail Cutting"
	}
]

**Get check list by standard ID**:

Method: GET <br>
API: /checklist?standard_id=21 <br>
Response: This API will return all the checklist for standard who's id is 21.

***

Table Name: **daily_checklist_report**

<html>
<body>
 <table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>student_id</td>
    <td>Id of the student</td>
  </tr>
  <tr>
    <td>checklist_id</td>
    <td>Id of the checklist</td>
  </tr>
  <tr>
    <td>date</td>
    <td>Date on which this record is taken</td>
  </tr>
  <tr>
    <td>comment</td>
    <td>text area</td>
  </tr>
  <tr>
    <td>status</td>
    <td>Done/Not Done</td>
  </tr>
</table>

<table>
  <tr>
    <th>id</th>
    <th>student_id</th>
    <th>checklist_id</th>
    <th>date</th>
    <th>status</th>
  </tr>
  <tr>
    <td>1</td>
    <td>11</td>
    <td>1</td>
    <td>2018-07-09</td>
    <td>Not Done</td>
  </tr>
  <tr>
    <td>2</td>
    <td>11</td>
    <td>2</td>
    <td>2018-07-09</td>
    <td>Not Done</td>
  </tr>
  <tr>
    <td>3</td>
    <td>11</td>
    <td>3</td>
    <td>2018-07-09</td>
    <td>Not Done</td>
  </tr>
  <tr>
    <td>3</td>
    <td>11</td>
    <td>4</td>
    <td>2018-07-09</td>
    <td>Not Done</td>
  </tr>
  <tr>
    <td>4</td>
    <td>11</td>
    <td>1</td>
    <td>2018-07-09</td>
    <td>Not Done</td>
  </tr>
</table>

11: Student Id

**Daily Report POST Request**:

Method: POST <br>
API: checklist/report <br>
Request body: <br>
{
	"date": "2018-07-09",
	"checklist_ids": [1, 2],
	"standard_id": 11,
	"division_id": 8,
	"student_id": 101,
	"status": "Not Done"
}

Student(id = 101) has not done tasks 1, 2.
</body>
</html>

