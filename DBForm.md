### The callable resources
name | call | method | input type | output type | used links | comment
--- |--- | --- | --- | --- | --- | ---
AddCourse | /course(/) | POST | course,course[] | course,course[] |out | | adds the component to the course
DeleteCourse | /course/:courseid(/)| DELETE | - | - | out | removes the component from the course
GetExistsCourseForms | /link/exists/course/:courseid(/)| GET | - | - | out | checks if the component is installed for the course
EditForm | /form(/form)/:formid(/)| PUT | form | form | out |
DeleteForm | /form(/form)/:formid(/)| DELETE | - | - | out |
AddForm | /form(/)| POST | form,form[] | form,form[] | out |
GetForm | /form(/form)/:formid(/)| GET | - | form | out |
GetCourseForms | /form/course/:courseid(/)| GET | - | form[] | out |
GetSheetForms | /form/exercisesheet/:esid(/)| GET | - | form[] | out |
GetExerciseForms | /form/exercise/:eid(/)| GET | - | form[] | out  |

### The variables
variable name| comment
--- | ---
:formid | a form identifier
:courseid | a course identifier
:esid | an exercise sheet identifier
:eid | an exercise identifier
### The links of the DBForm component
link name | call | method | request type | response type | comment
--- | --- | --- | --- | --- | ---
out | /query | POST | query | query | calls a component like DBQuery or DBQuery2