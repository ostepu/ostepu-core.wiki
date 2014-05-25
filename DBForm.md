### The callable resources

 |AddCourse 
--- |---
**call** | /course(/)
**method** | POST
**input type** | course,course[]
**output type** | course,course[]
**used links** | out
**comment** | adds the component to the course
- - -


 |DeleteCourse 
--- |---
**call** | /course/:courseid(/)
**method** | DELETE 
**input type** | -
**output type** | -
**used links** | out 
**comment** | removes the component from the course
- - -

 |GetExistsCourseForms 
--- |---
**call** |  /link/exists/course/:courseid(/)
**method** | GET 
**input type** | -
**output type** | -
**used links** | out 
**comment** | checks if the component is installed for the course
- - -

 |EditForm 
--- |---
**call** | /form(/form)/:formid(/)
**method** | PUT 
**input type** | form 
**output type** | form 
**used links** | out 
**comment** | 
- - -

 | DeleteForm 
--- |---
**call** | /form(/form)/:formid(/)
**method** | DELETE 
**input type** | -
**output type** | -
**used links** | out
**comment** | 
- - -

 |AddForm 
--- |---
**call** | /form(/)
**method** | POST 
**input type** | form,form[]
**output type** | form,form[]
**used links** | out
**comment** | 
- - -

 | GetForm 
--- |---
**call** | /form(/form)/:formid(/)
**method** | GET 
**input type** | -
**output type** | form 
**used links** | out
**comment** | 
- - -

 | GetCourseForms 
--- |---
**call** | /form/course/:courseid(/)
**method** | GET 
**input type** | -
**output type** | form[]
**used links** | out
**comment** | 
- - -

 | GetSheetForms 
--- |---
**call** | /form/exercisesheet/:esid(/)
**method** | GET 
**input type** | -
**output type** | form[]
**used links** | out
**comment** | 
- - -

 | GetExerciseForms 
--- |---
**call** | /form/exercise/:eid(/)
**method** | GET 
**input type** | -
**output type** | form[]
**used links** | out
**comment** | 

### The variables
variable name| comment
--- | ---
:formid | a form identifier
:courseid | a course identifier
:esid | an exercise sheet identifier
:eid | an exercise identifier

### The component links
link name | call | method | request type | response type | comment
--- | --- | --- | --- | --- | ---
out | /query | POST | query | query | calls a component like DBQuery or DBQuery2