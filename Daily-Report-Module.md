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
    <td>name</td>
    <td>Name of the checklist</td>
  </tr>
</table>

<table>
  <tr>
    <th>id</th>
    <th>name</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Homework</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Nail Cutting</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Hair Cutting</td>
  </tr>
</table>
</body>
</html>

**POST Request**:
{
  "name": "Homework"
}

**GET Response**:
[{
		"id": 1,
		"name": "Homework"
	},
	{
		"id": 2,
		"name": "Hair Cutting"
	}, {
		"id": 3,
		"name": "Nail Cutting"
	}
]

***

Table Name: **daily_report**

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
    <td>subject_id</td>
    <td>Id of the subject. (0 if this is other than homework.)</td>
  </tr>
  <tr>
    <td>status</td>
    <td>Done / Not Done</td>
  </tr>
</table>

<table>
  <tr>
    <th>id</th>
    <th>student_id</th>
    <th>checklist_id</th>
    <th>date</th>
    <th>subject_id</th>
    <th>status</th>
  </tr>
  <tr>
    <td>1</td>
    <td>11</td>
    <td>2</td>
    <td>2018-07-09</td>
    <td>0</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>2</td>
    <td>11</td>
    <td>3</td>
    <td>2018-07-09</td>
    <td>0</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>3</td>
    <td>11</td>
    <td>1</td>
    <td>2018-07-09</td>
    <td>201</td>
    <td>Not Done</td>
  </tr>
  <tr>
    <td>3</td>
    <td>11</td>
    <td>1</td>
    <td>2018-07-09</td>
    <td>202</td>
    <td>Done</td>
  </tr>
  <tr>
    <td>4</td>
    <td>11</td>
    <td>1</td>
    <td>2018-07-09</td>
    <td>203</td>
    <td>Done</td>
  </tr>
</table>

201: Marathi Subject Id,
202: Maths Subject Id,
203: English Subject Id,

11: Student Id

**Daily Report POST Request**:
{
	"date": "2018-07-09",
	"checklist_id": 1,
	"subject_id": 201,
	"standard_id": 11,
	"division_id": 8,
	"stundets_id": [101, 105],
	"status": "Not Done"
}
</body>
</html>

