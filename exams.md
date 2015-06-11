All the exams can be found on this page: [http://fi.cs.hm.edu/fi/rest/public/exam/date.xml](http://fi.cs.hm.edu/fi/rest/public/exam/date.xml)

## /exams/all
* **path**:
* **query**:
* **return** a list with all exams ordered by date and time.

## /exams/{moduleId}/{teacherId}
* **path**:
  * moduleId => represents a [Module](http://fi.cs.hm.edu/fi/rest/public/modul.xml).
  * teacherId => represents a [Person](http://fi.cs.hm.edu/fi/rest/public/person.xml).
* **query**:
* **return** a list with all exams, filtered by the module and teacher, ordered by date and time.