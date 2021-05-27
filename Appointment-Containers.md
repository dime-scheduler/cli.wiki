## Adding containers
### Command 

`addAppointmentContainer`

### Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| HandleDate | The date of the container handle | -a| --appointment |
| HandleLocked | The status of the container handle | -o | --container |

### Example

```cmd
dimescheduler addAppointmentContainer
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
-a "GUID"
-o "Container 1"
```

## Removing appointment containers

🚧 Not available yet