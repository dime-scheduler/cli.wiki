## Command

`appointmentcontainer`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| Appointment | The appointment | -a | --appointment |
| Container | The container name | -o | --container |

## Example

```cmd
dimescheduler appointmentcontainer
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
-a "GUID"
-o "Container 1"
```