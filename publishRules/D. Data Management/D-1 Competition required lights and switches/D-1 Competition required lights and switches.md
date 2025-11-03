Vehicles are required to have certain indicator lights and switches installed and functioning in the vehicle to run dynamic events at the competition.

```dataview
TABLE WITHOUT ID link(file.link, requirementID) as ID, requirementText, verificationText
FROM "D. Data Management/D-1 Competition required lights and switches" AND #requirement
SORT file.name ASC
```
