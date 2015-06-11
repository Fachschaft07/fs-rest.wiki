## /blackboard/all
* **path**:
* **query**:
* **return** a list with all entries from the blackboard.

## /blackboard/all?search=...
* **path**:
* **query**:
  * search => is a full content search.
* **return** a list with all entries from the blackboard filtered by the content.

## /blackboard/{studyGroup}/all
* **path**:
  * studyGroup => represents the group (eg. IF, IB, IC,...).
* **query**:
* **return** a list with all entries from the blackboard filtered by the study group.

## /blackboard/{studyGroup}/{semester}/all
* **path**:
  * studyGroup => represents the group (eg. IF, IB, IC,...).
  * semester => represents the semester (eg. 1, 2, 3,...).
* **query**:
* **return** a list with all entries from the blackboard filtered by the study group and semester.

## /blackboard/{studyGroup}/{semester}/{letter}/all
* **path**:
  * studyGroup => represents the group (eg. IF, IB, IC,...).
  * semester => represents the semester (eg. 1, 2, 3,...).
  * letter => represents the letter (eg. A, B, C).
* **query**:
* **return** a list with all entries from the blackboard filtered by the study group, semester and letter.