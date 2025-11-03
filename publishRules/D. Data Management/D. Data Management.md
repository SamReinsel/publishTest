```dataview
LIST
FROM "D. Data Management"
SORT file.name ASC
```

```dataview
TABLE WITHOUT ID link(file.link, requirementID) as ID, requirementText, verificationText
FROM "D. Data Management" AND #requirement
SORT file.name ASC
```
