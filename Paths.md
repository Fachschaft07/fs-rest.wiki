## /exams
All the exams can be found on this page: [http://fi.cs.hm.edu/fi/rest/public/exam/date.xml](http://fi.cs.hm.edu/fi/rest/public/exam/date.xml)
### /exams/all
* **path**:
* **query**:
* **return** a list with all exams ordered by date and time.

### /exams/{moduleId}/{teacherId}
* **path**:
  * moduleId => represents a [Module](http://fi.cs.hm.edu/fi/rest/public/modul.xml).
  * teacherId => represents a [Person](http://fi.cs.hm.edu/fi/rest/public/person.xml).
* **query**:
* **return** a list with all exams, which match the module and teacher, ordered by date and time.

## /jobs
### /jobs/all
* **path**:
* **query**:
* **return** a list with all jobs.

## /blackboard
### /blackboard/all
* **path**:
* **query**:
* **return** a list with all entries from the blackboard.

### /blackboard/all?search=...
* **path**:
* **query**:
  * search => is a full content search.
* **return** a list with all entries from the blackboard which matche the search.

### /blackboard/{studyGroup}/all
* **path**:
  * studyGroup => represents the group (eg. IF, IB, IC,...).
* **query**:
* **return** a list with all entries from the blackboard which belong to the study group.

### /blackboard/{studyGroup}/{semester}/all
* **path**:
  * studyGroup => represents the group (eg. IF, IB, IC,...).
  * semester => represents the semester (eg. 1, 2, 3,...).
* **query**:
* **return** a list with all entries from the blackboard which belong to the study group and semester.

### /blackboard/{studyGroup}/{semester}/{letter}/all
* **path**:
  * studyGroup => represents the group (eg. IF, IB, IC,...).
  * semester => represents the semester (eg. 1, 2, 3,...).
  * letter => represents the letter (eg. A, B, C).
* **query**:
* **return** a list with all entries from the blackboard which belong to the study group, semester and letter.

## /news
### /news/all
### /news/all?search=...

## /meetings
### /meetings/all
### /meetings/holidays

## /rooms
### /rooms/all
### /rooms/all?search=...

## /presences
### /presences/all

## /publicTransport
### /publicTransport/all

## /meals
### /meals/{location}/all
