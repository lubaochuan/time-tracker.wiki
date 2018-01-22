story 1: as a mom I want to be able to
* add a student (name)
* edit a student
* delete a student **> delete all records and subjects belong to the student

story 2: as a mom I want to be able to
* add a subject (name, core) for a student
* edit a subject
* delete a subject **> delete just the subject and keep all records

story 3: as a mom I want to be able to
* add a record by picking a student and a subject
* edit a record (duration, note)
* delete a record

story 4: as a mom I want to be able to
* view all records of a student
* delete all records of a student

story 5: as a mom I want to be able to
* view a monthly report of a student
* email a report to myself

story 6: as a mom I want to reset the database
* delete all records, but keep students and subjects
* delete all subjects, but keep students and records
* delete all students along with subjects and records

shape of data
```
{
  students:[
    {name: 'Esther Lu',
     subjects: [{name: 'Math', core:true}, {name:'History', core:false}],
     records: [
       {subject: 'Math', date: '2017*12*10', duration: 60, note: ''},
       {subject: 'History', date: '2017*12*10', duration: 120, note: 'good'}
     ]},
    {name: 'Anna Lu',
     subjects: [{name: 'Math', core:true}, {name:'History', core:false}],
     records: [
       {subject: 'Math', date: '2017*12*10', duration: 60, note: ''},
       {subject: 'History', date: '2017*12*10', duration: 120, note: 'good'}
    ]},
  ],
}
```
