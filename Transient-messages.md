## Publishing transient messages
### Command 

`addTransientMessage`

### Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Text | The name of the pin | -n  |  --name
| Severity | The severity of the message.  | -s | --severity |
| User | The user to publish the message to | -a | --to |

The severity value expects an integer value: 
- Verbose (1)
- Debug (2)
- Info (3)
- Warning (4)
- Error (5)
- Fatal (6)

### Example

```cmd
dimescheduler addTransientMessage
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
-t Hello world
-s 4
-a Admin
```