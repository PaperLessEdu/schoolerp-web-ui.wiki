# Get Attendance Details by StandardId, DivisionId and Month

**Post Request 1:**
If month is 00 then send all the attendance details for selected StandardId and DivisionId
{ 
  "month": "00",
  “standard_id”: 1,
  “division_id”: 1
}

**Post Request 2:**
If month is 01 then send January month attendance details for selected StandardId and DivisionId
{
   "month": "01",
   “standard_id”: 1,
   “division_id”: 1
}

**Month Map**
* Jan: 01
* Feb: 02
* Mar: 03
* Apr: 04

**Response:**
{
 	"attendance": [{
 		"student_id": 1,
 		"absentDays": 3,
 		"firstName": "abc",
 		"middleName": "abc",
 		"lastName": "abc",
	        "absentDates": ["2017-09-11", "2017-09-10", "2017-09-09"]
 	}, {
 		"student_id": 2,
 		"absentDays": 5,
 		"firstName": "abc",
 		"middleName": "abc",
 		"lastName": "abc",
	        "absentDates": ["2017-09-11", "2017-09-10", "2017-09-09"]
 	}, {
 		"student_id": 3,
 		"absentDays": 1,
 		"firstName": "abc",
 		"middleName": "abc",
 		"lastName": "abc",
	        "absentDates": ["2017-09-11", "2017-09-10", "2017-09-09"]
 	}]
 }

