### StartTest _name_, _description_
Begins a test of given name and description. The command returns for the test a unique id  

### LogTestInfo _id_, _status_, _description_
Appends an info to a test identified by an id

Status may have one of following values: Skip, Info, Pass, Warning, Fail, Error, Fatal

### EndTest _id_, _status_, _description_
Ends a test identified by an id

Status may have one of following values: Skip, Info, Pass, Warning, Fail, Error, Fatal