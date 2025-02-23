My goal is to create an application for reading and editing nested lists in plain-text file format.

# version 1.0.0
```
project 0:
Note 0
	- item 0 0 @mark
	Note 0 0
	* item 0 1
		* item 0 1 0 @done
		Note 0 1 0
project 1:
	* item 1 0
	- item 1 1
```

# version 2.0.0 (coming soon)
```
project 0:
Note 0
	- item 0 0 @mark
	Note 0 0
	> item 0 1
		x item 0 1 0
		Note 0 1 0
project 1:
	* item 1 0
	- item 1 1
```
