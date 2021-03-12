## Adding resource live location

### Command 

`addLiveResourceLocation`

### Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Resource number | The name of the category | -r  |  --resourceno
| Latitude | The latitude | -x | --latitude |
| Longitude | The longitude | -y | --longitude |


### Example

This example puts resource identified by number 'LINDA' on top of Mount Kilimanjaro:

```cmd
dimescheduler addLiveResourceLocation
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
-r LINDA
-x -3.066873
-y 37.356252
```

## resource live location

🚧 Not available yet