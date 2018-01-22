feature 1 (story 1)
scenario 1:
1. add a new student, which should appear in student list
2. change his/her name, change should be visible
3. delete the student, which should disappear from the student list
4. repeat the steps after some records has been added, check the student name associated with the records changes accordingly

scenario 2:
- add student with no/empty name should fail
- change a student to empty should fail

feature 2 (story 2)
scenario 1:
1. add a new subject, which should appear in subject list (core subject should have a gold  background and a non-core subject should have a blue background)
2. change subject name or core or both should work
3. can add same subject to different students
4. when deleting a subject, a user should be prompted to confirm and see a warning that the records associated with the subject will stay

scenario 2:
1. adding a new subject with an existing name should fail
2. change subject name to an existing one should fail

feature 3 (story 3)
scenario 1:
1. add a new record by selecting a student and a subject
2. go to "all records" to select a student and edit a record: subject, date, duration, and note
3. when deleting a record, a user should be prompted to confirm

feature 4 (story 4)
scenario 1:
1. selecting a student should show all records associate with the student in anti-chronological order, if multiple records exist for the same day the one added last should appear first
2. all records can be exported to csv format and sent to an email address
3. can delete all records for all students to clear the database  

feature 5 (story 5)
scenario 1:
1. can select a student to view his/her monthly report, the sums should be correct
2. can send report to an email address

feature 6 (story 6)
scenario 1:
1. delete all records, but keep students and subjects
2. delete all subjects, but keep students and records
3. delete all students along with subjects and records