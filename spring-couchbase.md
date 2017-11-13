## Exposed Apis
###. Add Student. HTTP Method: POST
```
http://localhost:8080/sarojtutorial/student
```
```
{
	"studentId": "0007",
	"firstName": "sk1",
	"lastName": "rt",
	"address": {
		"city": "SFO",
		"state": "CA",
		"zipCode": "94567",
		"country": "UK"
	}
}
```

###2. Get Student By first name. HTTP Method: GET
```
http://localhost:8080/studenttutorial/student?fName=saroj
```
###3. Get Student By Id. HTTP Method: GET
```
http://localhost:8080/studenttutorial/student/001
```
###4. Delete Student. HTTP Method: DELETE
```
http://localhost:8080/studenttutorial/student
```
```
{
	"studentId": "0007",
	"firstName": "sk1",
	"lastName": "rt",
	"address": {
		"city": "SFO",
		"state": "CA",
		"zipCode": "94567",
		"country": "UK"
	}
}
```
