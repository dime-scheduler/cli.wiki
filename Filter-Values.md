## Command 

`filtervalue`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| Group | The unique identifier of the filter group | |--group |
| Value | The filter value | |--value |

## Examples

Create or update a record:

```cmd
dimescheduler filtervalue
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
--name Filter Group 1
--value Filter Value 1
```