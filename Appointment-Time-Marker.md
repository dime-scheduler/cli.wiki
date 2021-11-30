## Command 

`appointmenttimemarker`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| Source App| | | --sourceapp |
| Source Type ||| --sourcetype|
| Appointment ID |||  --appointmentid|
|TimeMarker|||--timemarker|
|Appointment GUID |||--appointmentguid|
|Sent From Back Office |||--sentfrombackoffice|
## Example

```cmd
dimescheduler appointmenttimemarker
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
```