**Examination Module**
1. Create exam 
Table Name: exam_master
Method: POST</br>
URL: http://18.221.99.177:8080/exam
Request body:

{
      "exam_master_id": 1, (Primary key: this will not be part of request payload)
      "name": "",
      "standardId": 1 (Foreign key of standard table)
}

***

2. Schedule Exam
Table Name: exam_timetable
Method: POST</br>
URL: http://18.221.99.177:8080/exam/schedule
Request body:

{
      "exam_timetable_id": 1, (Primary key: this will not be part of request payload)
      "subjectId": 1, //(Foreign key of subject table)
      "exam_master_id", //(Foreign key of exam_master table)
      "examType": "Oral", //(Possible value: Theory, Oral, Practical)
      "date": "2/2/2018",
      "startTime": "2.30PM",
      "endTime": "3.30PM",
      "outOfMarks": 100,
      "passingMarks": 35,
      "standardId": 1 (Foreign key of standard table)
}
