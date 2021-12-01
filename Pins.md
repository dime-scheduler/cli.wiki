A pin is a visual indicator to render the marker's background color of a task on the map.

## Command 

`pin`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| Name | The name of the pin | -n  |  --name
| Color | The hex color e.g. #6e62b5 | -h | --hex |

## Example

```cmd
dimescheduler pin
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
-n Service order status
-h #32a852
```