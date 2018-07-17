**Examination Module**
1. Create exam

Table Name: **exam_master**

Method: POST</br>
<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>exam_master_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>academicYearId</td>
    <td>Foreign key of academic year table</td>
  </tr>
  <tr>
    <td>standardId</td>
    <td>Foreign key of standard table</td>
  </tr>
  <tr>
    <td>name</td>
    <td></td>
  </tr>
</table>
</body>
</html>

***

2. Schedule Exam

Table Name: **exam_timetable**

Method: POST

<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>exam_timetable_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>exam_master_id</td>
    <td>Foreign key of exam_master table</td>
  <tr>
    <td>subjectId</td>
    <td>Foreign key of subject table</td>
  </tr>
  <tr>
    <td>examType</td>
    <td></td>
  </tr>
  <tr>
    <td>date</td>
    <td></td>
  </tr>
  <tr>
    <td>startTime</td>
    <td></td>
  </tr>
  <tr>
    <td>endTime</td>
    <td></td>
  </tr>
  <tr>
    <td>outOfMarks</td>
    <td></td>
  </tr>
  <tr>
    <td>passingMarks</td>
    <td></td>
  </tr>
  <tr>
    <td>scoreType</td>
    <td></td>
  </tr>
</table>
</body>
</html>

Request Payload for first two API's

{
  "academicYearId": 1,
  "standardId": 1,
  "name": "Unit Test 1",
  "examSchedule": [
    {
      "subjectId": 1,
      "distribution": [
        {
          "examType": "Theory",
          "date": "",
          "startTime": "",
          "endTime": "",
          "scoreType": "Marks",
          "outOfMarks": 50,
          "passingMarks": 35
        },
        {
          "examType": "Oral",
          "date": "",
          "startTime": "",
          "endTime": "",
          "scoreType": "Grade",
          "outOfMarks": null,
          "passingMarks": null
        },
        {
          "examType": "Practical",
          "date": "",
          "startTime": "",
          "endTime": "",
          "scoreType": "Marks",
          "outOfMarks": 30,
          "passingMarks": 12
        }
      ]
    }
  ]
}
***

3. Exam Result

Table Name: **exam_result**

Method: POST

<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>exam_result_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>standardId</td>
    <td>Foreign key of standard table</td>
  </tr>
  <tr>
    <td>exam_master_id</td>
    <td>Foreign key of exam_master table</td>
  </tr>
  <tr>
    <td>exam_timetable_id </td>
    <td>Foreign key of exam_timetable_id</td>
  </tr>
  <tr>
    <td>score</td>
    <td></td>
  </tr>
</table>
</body>
</html>