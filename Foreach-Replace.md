
Template
```
foreach varlist blockstart

foreach content blockstart

foreach content blockend
foreach varlist blockend
```

Example
```
foreach varlist blockstart
GetGroup1Q1
GetGroup1QAddressMatch
GetGroup1QOwnerOfficer
GetGroup1QLiabilityCheck
GetGroup1QBadAddress
GetGroup1QDisposableEmail
GetGroup1QDuplicateEmail
GetGroup2QBadAddress
GetGroup3QContributionsCheck

foreach content blockstart
GetGroup1Q1 = "GetGroup1Q1"
foreach content blockend
foreach varlist blockend
```

To process, make sure you click "Cyberia Pre Process"