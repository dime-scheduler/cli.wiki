Filter groups are categories of filter values. A filter group holds a set of related values that make sense to an organization. Typical filter groups would be skills and regions, but there is no limit to what it means.

## Command 

`filtergroup`

## Parameters

| Name | Description |Short option | Long option
| --- | --- | --- | --- |
| Url | The full URI to Dime.Scheduler, e.g. https://www.mydimescheduler.io |-u | --URI |
| User | The e-mail address of the forms account | -c | --user |
| Password | The password of the forms account | -p | --password 
| Action | Append or delete | -a to append / -d to delete | --append or --delete |
| Name | The unique identifier to describe the job | |--name |

## Examples

Create or update a record:

```cmd
dimescheduler filtergroup
-a
-u https://mydimescheduler.io
-c myadministrator@mydimescheduler.com
-p mystrongpassword
--name Filter Group 1
```