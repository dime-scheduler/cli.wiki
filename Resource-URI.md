## Command 

`resourceuri`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| Resource Number | The name of the category | N/A  |  --resourceno
| Link | The URI| N/A | --link |
| Description | The text to describe the URI | N/A | --description |

## Example

```cmd
dimescheduler resourceuri
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
--resourceno RESOURCE_001
--link https://www.google.com
--description Google
```