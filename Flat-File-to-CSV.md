# Tutorial

![](https://user-images.githubusercontent.com/6025683/38753160-8f38de32-3f2b-11e8-9656-b7c74e1615b3.png)

A window should pop up.

![](https://user-images.githubusercontent.com/6025683/38753161-8f4821b2-3f2b-11e8-8d65-a2af4cf8ba59.png)

Load your flat file

![](https://user-images.githubusercontent.com/6025683/38753165-8f783cda-3f2b-11e8-9f2d-179550b0dabb.png)

Enter your format in CSV format (see Format above)

![](https://user-images.githubusercontent.com/6025683/38753164-8f69e144-3f2b-11e8-8831-faac53143e6c.png)

Process or Save your file

![](https://user-images.githubusercontent.com/6025683/38753163-8f6064fc-3f2b-11e8-92b0-083e5e8ae4a0.png)


# Format (v2)
```
Section blockstart
[Field Name]=[Value]
[Field Name],[Field Size]
Section blockend
```
Ex:
```
Section blockstart
Record Type=1
Record Type,1
Priority Code,2
Immediate Destination,10
File ID(Immediate Origin),10
File Creation Date,6
File Creation Time,4
File ID Modifier,1
Record Size,3
Blocking Factor,2
Format Code,1
Immediate Destination Name,23
Immediate Origin Name,23
Reference Code,8
Section blockend

Section blockstart
Record Type=5
Record Type,1
Service Class Code,3
Company Name,16
Company Discretionary Data,20
Company ID,10
Standard Entry Class Code,3
Company Entry Description,10
Company Descriptive Date,6
Effective Entry Date,6
Settlement Date,3
Originator Status Code,1
Originating DFI Identification,8
Batch Number,7
Section blockend

Section blockstart
Record Type=6
Record Type,1
Transaction Code,2
Receiving DFI Identification,8
Check Digit,1
DFI account number,17
Amount,10
Identification Number,15
Receiving Company Name,22
Discretionary Data,2
Addenda record indicator,1
Trace number,15
Section blockend

Section blockstart
Record Type=8
Record Type,1
Service Class Code,3
Entry/Addenda Count,6
Entry Hash,10
Total Debit Entry Dollar Amount,12
Total Credit Entry Dollar Amount,12
Company Identification,10
Message Authentication Code,19
Reserved Field,6
Originating DFI Identification,8
Batch Number,7
Section blockend

Section blockstart
Record Type=9
Record Type,1
Batch Count,6
Block Count,6
Entry Addenda Count,8
Entry Hash,10
Total Debit Entry Dollar Amount,12
Total Credit Entry Dollar Amount,12
Reserved,39
Section blockend
```

# Grouping functionality
The checkbox for "Grouping Sections" changes the output by putting all lines in the same group under one heading.
![](https://user-images.githubusercontent.com/6025683/39008655-4cb45cb6-43d7-11e8-92bb-abd87eaf9981.png)