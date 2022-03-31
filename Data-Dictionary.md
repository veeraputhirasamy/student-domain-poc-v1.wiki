## Student-Table
| columnname | initialVersion | datatype | Description |
| :--- | :---: | :---: | ---: |
| ``` PK  ``` | 0.0 | String | The School_Number along with classyear and studentstaus of the associated Schools record. ``` SCHOOL#${schoolid}#CLASSYEAR#${classYear}#STUDENTSTATUS#${studentStatus} ``` |
| ``` SK  ``` | 0.0 | String | The student user ID for logging in to PowerSchool Parent. ``` STUDENT#${NID} ``` |
| ``` GSI1PK ``` | 0.0 | String | Stores student user ID for logging in to PowerSchool Parent. ``` STUDENT#${NID} ``` |
| ``` GSI1SK ``` | 0.0 | String | Stores Students testType associated Schools record. ``` TEST#${testType} ```|
| ``` GSI2PK ``` | 0.0 | String | The School_Number along with studentstaus of the associated Schools record. ``` SCHOOL#${school.id}#STUDENTSTATUS#${studentStatus} ```|
| ``` GSI2SK ``` | 0.0 | String | Stores student user ID for logging in to PowerSchool Parent. ``` STUDENT#${NID} ``` |
| studentId | 0.0 | String | stores the studentid |
| districtId | 0.0 | String | stores the districtId |
| districtName | 0.0 | String | stores the districtName |
| schoolId | 0.0 | String | stores the schoolId |
| schoolName | 0.0 | String | stores the schoolName |
| firstName | 0.0 | String | Students first name. |
| lastName | 0.0 | String | Students last name. |
| middleName | 0.0 | String | Students middle name. |
| classYear | 0.0 | Number(10,0) | Stores the calculated graduation class year. |
| state | 0.0 | String | State element of address. |
| school | 0.0 | String | Stores the School name. |
| counsellorId | 0.0 | String | Stores the CounsellerID. |
| counsellorName | 0.0 | String | Stores the CounsellorName. |
| group | 0.0 | String | Stores the GroupID, GroupName. |
| DOB | 0.0 | Date | Date of birth. |
| ethnicity | 0.0 | String | Heritage background of a student. The codes assigned here are stored in the Gen Table [6] Cat=Ethnicity. These are set in school setup. |
| gender | 0.0 | String | M=Male F=Female. |
| status | 0.0 | String | student active status eg: 0-inactive, 1-active |
| CT | 0.0 | Date | Stores test score creation time in ISO string |
| MD | 0.0 | Date | Stores test score modified time in ISO string  |
| ET | 0.0 | Date | entity type eg: student |
| NID | 0.0 | String | naviance student id |

## Student-Test-Score-Table

| columnname | initialVersion | datatype | Description |
| :--- | :---: | :---: | ---: |
| ``` PK  ``` | 0.0 | String | The School_Number along with classyear and studentstaus of the associated Schools record. ``` SCHOOL#${schoolid}#CLASSYEAR#${classYear}#STUDENTSTATUS#${studentStatus} ```|
| ``` SK  ``` | 0.0 | String | The student user ID for logging in to PowerSchool Parent. ``` STUDENT#${NID}  ``` |
| ``` GSI1PK ``` | 0.0 | String | Stores student user ID for logging in to PowerSchool Parent. ``` STUDENT#${NID} ``` |
| ``` GSI1SK ``` | 0.0 | String | Stores Students testType associated Schools record. ``` TEST#${testType} ```|
| testName | 0.0 | String | stores student scores. |
| testType | 0.0 | String | Stores the Test Type Ex: SAT_V2. |
| testDate | 0.0 | String | Stores The date the test was conducted in YYYY-MM-DD or YYYY-MM format. |
| score | 0.0 | Object | Stores the student test score { "math": 700,"verbal": 700,"total": 1400} |
| studentId | 0.0 | String | stores the studentid |
| schoolId | 0.0 | String | stores the schoolId |
| classYear | 0.0 | Number(10,0) | Stores the calculated graduation class year. |
| CT | 0.0 | Date | Stores test score creation time in ISO string |
| MD | 0.0 | Date | Stores test score modified timein ISO string  |
| ET | 0.0 | Date | Stores entity type eg: testscore |
| NID | 0.0 | String | naviance student id |

