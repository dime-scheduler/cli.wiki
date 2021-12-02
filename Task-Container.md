## Command

`taskcontainer`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| Source App | The source app | N/A | --sourceapp |
| Source Type| The source type | N/A | --sourcetype|
| Job Number  | The job's unique identifier | N/A | --jobno |
| Task Number | The task's unique identifier | N/A | --taskno |
| Name | The container name | /NA | --name |
| Index | The index | /NA | --index |

## Example

```cmd
dimescheduler taskcontainer
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
-a "GUID"
--name "Container 1"
--sourceapp "CLI"
--sourcetype "CLI"
--jobno "CLI"
--task "CLI_TASK_001"
--index 5
```