# university schema

Generated from local SQL Server instance.

## dbo.acad_positions

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| acad_position | varchar(40) | NO |  |
| overtime_rate | decimal(6,2) | NO |  |

## dbo.departments

## dbo.employees

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| employee_id | int | NO |  |
| surname | varchar(30) | NO |  |
| first_name | varchar(25) | NO |  |
| employment_date | date | YES |  |
| PESEL | char(11) | YES |  |

## dbo.grades

## dbo.groups

## dbo.lecturers

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| lecturer_id | int | NO |  |
| acad_position | varchar(40) | YES |  |
| department | varchar(100) | NO |  |

Foreign keys

- FK__lecturers__acad___412EB0B6: dbo.lecturers.acad_position -> dbo.acad_positions.acad_position
- FK__lecturers__depar__4316F928: dbo.lecturers.department -> dbo.departments.department
- FK__lecturers__lectu__4222D4EF: dbo.lecturers.lecturer_id -> dbo.employees.employee_id

## dbo.modules

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| module_id | int | NO |  |
| module_name | varchar(50) | NO |  |
| no_of_hours | tinyint | NO |  |
| lecturer_id | int | YES |  |
| preceding_module | int | YES |  |
| department | varchar(100) | NO |  |

Foreign keys

- FK__modules__departm__4F7CD00D: dbo.modules.department -> dbo.departments.department
- FK__modules__lecture__4E88ABD4: dbo.modules.lecturer_id -> dbo.lecturers.lecturer_id
- FK__modules__precedi__4D94879B: dbo.modules.preceding_module -> dbo.modules.module_id

## dbo.student_grades

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| student_id | int | NO |  |
| module_id | int | NO |  |
| exam_date | date | NO |  |
| grade | decimal(2,1) | NO |  |

Primary key

student_id, module_id, exam_date

Foreign keys

- FK__student_g__grade__5812160E: dbo.student_grades.grade -> dbo.grades.grade
- FK__student_grades__571DF1D5: dbo.student_grades.student_id -> dbo.students_modules.student_id
- FK__student_grades__571DF1D5: dbo.student_grades.module_id -> dbo.students_modules.module_id

## dbo.students

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| student_id | int | NO |  |
| surname | varchar(30) | NO |  |
| first_name | varchar(25) | YES |  |
| date_of_birth | date | YES |  |
| group_no | char(10) | YES |  |

## dbo.students_modules

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| student_id | int | NO |  |
| module_id | int | NO |  |
| planned_exam_date | date | YES |  |

Primary key

student_id, module_id

Foreign keys

- FK__students___modul__534D60F1: dbo.students_modules.module_id -> dbo.modules.module_id
- FK__students___stude__5441852A: dbo.students_modules.student_id -> dbo.students.student_id

## dbo.sysdiagrams

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| name | sysname | NO |  |
| principal_id | int | NO |  |
| diagram_id | int | NO |  |
| version | int | YES |  |
| definition | varbinary(max) | YES |  |

## dbo.tuition_fees

Columns

| column | type | nullable | default |
| --- | --- | --- | --- |
| payment_id | int | NO |  |
| student_id | int | NO |  |
| fee_amount | decimal(7,2) | NO |  |
| date_of_payment | date | NO | (getdate()) |

## (12 rows affected).

