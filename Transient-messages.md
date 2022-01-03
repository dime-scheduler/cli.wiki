## Command 

`transientmessage`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Text | The name of the pin | -m  |  --message
| Severity | The severity of the message.  | -s | --severity |
| User | The user to publish the message to | -a | --to |

The severity value expects an integer value: 
- Verbose (0)
- Debug (1)
- Info (2)
- Warning (3)
- Error (4)
- Fatal (5)

## Example

```cmd
dimescheduler transientMessage
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
-t Hello world
-s 4
-a Admin
```