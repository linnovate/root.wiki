## User 
The mean.io basic user object.
```
{
  name: String,
  .
  .
  roles: [String]
}
```
## Profile
Profile
## Project
```
 {
  title: String,
  desctiption: String,
  administrator: uid,
  dueDate: Date
}
```
## Discussion 
``` 
{
  project: pid,
  title: String,
  description: string,
  dueDate: Date,
  tags: [String/ tId],
  status: String,
  group: {
    administrator: userId
    participants: [userId]
  }		
}
```
## Task
```
{
  discussion	: did,
  responsible: uid,
  dueDate: Date,
  title: String,
  description: String,
  status: String,
  updates: [],
  docs: [],
  refTasks [],
  watchers: [uid]
}
```