## Command 

`task`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| JobNo | The unique identifier to describe the job | |--jobno | 
| TaskNo | The unique identifier to describe the task || --taskno |
| ShortDescription | A short description to describe the task|| --shortdescription |

## Examples

Create or update a category:

```cmd
dimescheduler task
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
--jobno Hello World
--taskno Hello world
--shortdescription Joy to the world
```