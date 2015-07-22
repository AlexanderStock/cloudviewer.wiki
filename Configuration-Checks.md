# # List of checks:

## Cluster:

- Issues:          Searches for all Cluster Issues
- Alarmstate:      Searches for all Cluster Alarms
- DRSstate:        Checks "vmotionRate","enableVmBehaviorOverrides","enabled" for given Standardvalues
- DASstate:        Checks "hostMonitoring","admissionControlEnabled","enabled" for given Standardvalues
- Overallstatus    Checks the Overall status (red,yellow,green)

## Host:

- Issues:          Searches for all Host Issues
- Alarmstate:      Searches for all Host Alarms
- Connectionstate: Checks the connection state of the host
- Hardware:        Checks the Hardware Status of the Host (CIM)
- ServiceState:    Checks status of a Service against a given value
- Networkstate:    Checks all configured Networkconections and checks the switchmtu size which can be given as Standardvalue
- Overallstatus    Checks the Overall status (red,yellow,green)

## Datastore: