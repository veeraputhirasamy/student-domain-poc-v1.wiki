## Student-Table
| columnname | initialVersion | datatype | Description |
| --- | --- | --- | --- |
| ``` SCHOOL#<schoolid> ``` | 0.0 | Number(10,0) | The School_Number of the associated Schools record. |
| ``` STUDENT#<studentid> ``` | 0.0 | Number(10,0) | The student user ID for logging in to PowerSchool Parent. Indexed |
| firstName | 0.0 | Varchar(50) | Students first name. |
| lastName | 0.0 | Varchar(50) | Students last name. |
| middleName | 0.0 | Varchar(50) | Students middle name. |
| classYear | 0.0 | Number(10,0) | Stores the calculated graduation class year. |
| state | 0.0 | Varchar(2) | State element of address. |
| school | 0.0 | Varchar(50) | Stores the School name. |
| counsellor | 0.0 | Varchar(50) | Stores the CounsellerID, CounsellorName. |
| district | 0.0 | Varchar(50) | Stores the DistrictID, DistrictName. |
| group | 0.0 | Varchar(50) | Stores the GroupID, GroupName. |
| DOB | 0.0 | Date | Date of birth. |
| ethnicity | 0.0 | Varchar(20) | Heritage background of a student. The codes assigned here are stored in the Gen Table [6] Cat=Ethnicity. These are set in school setup. |
| gender | 0.0 | Varchar(2) | M=Male F=Female. |
| status | 0.0 | Varchar(20) | Active, InActive. |

## Student-Test-Score-Table
| columnname | initialVersion | datatype | Description |
| --- | --- | --- | --- |
| ``` STUDENT#<studentid> ``` | 0.0 | Number(10,0) | The student user ID for logging in to PowerSchool Parent. Indexed. |
| ``` TEST#<testid> ``` | 0.0 | Number(10,0) | The student Test ID to map a School, Student,Test. Indexed. |
| testName | 0.0 | Varchar(20) | stores student scores. |
| schoolId | 0.0 | Number(10,0) | The School_Number of the associated Schools record. |
| testType | 0.0 | Varchar(20) | Stores the Test Type Ex: SAT_V2. |
| gradeLevel | 0.0 | Varchar(20) | Stores the GradeLevel Ex: 8,9,10. |
| testDate | 0.0 | Date | Stores The date the test was conducted in YYYY-MM-DD or YYYY-MM format. |
| score | 0.0 | Object | Stores the student test score { "math": 700,"verbal": 700,"total": 1400} |


