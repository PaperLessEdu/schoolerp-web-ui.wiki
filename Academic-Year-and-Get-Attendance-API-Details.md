# **Attendance Report**
## Define Academic Year

We will add one screen to create Academic Year.
### Academic Year Post JSON
* {
	"name": "2018-2019",
	"startDate": "19 / 06 / 2018",
	"endDate": "24 / 04 / 2019",
	“weekendType”: “”,
	“isCurrent”: true
}

### Get All Academic Years JSON Response
* [{
	“Id”: 1,
	"name": "2018-2019",
	"startDate": "19 / 06 / 2018",
	"endDate": "24 / 04 / 2019",
	"staurdayClosed": true,
	"alternateSaturdayClosed": false
}]

## Attendance Report POST API
### Request Body:
* {
	“standard_id”: 1,
      “division_id”: 1
}

* Response Body:
{
	"attendance": [{
			"student_id": 1,
			"absentDays": 3
		},
		{
			"student_id": 2,
			"absentDays": 5
		},
		{
			"student_id": 3,
			"absentDays": 1
		}
	]
}


