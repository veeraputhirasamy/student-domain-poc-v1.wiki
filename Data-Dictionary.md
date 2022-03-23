## Student-Table
| columnname | initialVersion | datatype | Description |
| --- | --- | --- | --- |
| SchoolID | 0.0 | Number(10,0) | The School_Number of the associated Schools record. |
| StudentID | 0.0 | Number(10,0) | The student user ID for logging in to PowerSchool Parent. Indexed |
| FirstName | 0.0 | Varchar(50) | Students first name. |
| LastName | 0.0 | Varchar(50) | Students last name. |
| MiddleName | 0.0 | Varchar(50) | Students middle name. |
| ClassYear | 0.0 | Number(10,0) | Stores the calculated graduation class year. |
| State | 0.0 | Varchar(2) | State element of address. |
| School | 0.0 | Varchar(50) | Stores the School name. |
| Counsellor | 0.0 | Varchar(50) | Stores the CounsellerID, CounsellorName. |
| District | 0.0 | Varchar(50) | Stores the DistrictID, DistrictName. |
| Group | 0.0 | Varchar(50) | Stores the GroupID, GroupName. |
| DOB | 0.0 | Date | Date of birth. |
| Ethnicity | 0.0 | Varchar(20) | Heritage background of a student. The codes assigned here are stored in the Gen Table [6] Cat=Ethnicity. These are set in school setup. |
| Gender | 0.0 | Varchar(2) | M=Male F=Female. |
| Status | 0.0 | Varchar(20) | Active, InActive. |

## Student-Test-Score-Table
| columnname | initialVersion | datatype | Description |
| --- | --- | --- | --- |
| StudentID | 0.0 | Number(10,0) | The student user ID for logging in to PowerSchool Parent. Indexed. |
| TestID | 0.0 | Number(10,0) | The student Test ID to map a School, Student,Test. Indexed. |
| TestName | 0.0 | Varchar(20) | stores student scores. |
| SchoolId | 0.0 | Number(10,0) | The School_Number of the associated Schools record. |
| TestType | 0.0 | Varchar(20) | Stores the Test Type EX: SAT_V2. |
| GradeLevel | 0.0 | Varchar(20) | Stores the GradeLevel Ex: 8,9,10. |
| TestDate | 0.0 | Date | Stores The date the test was conducted in YYYY-MM-DD or YYYY-MM format. |
| Score | 0.0 | Object | Stores the student test score { "math": 700,"verbal": 700,"total": 1400} |


