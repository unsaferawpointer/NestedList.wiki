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

Symbols and their meanings:

**-** or **\*** - A regular list item. These symbols are interchangeable and denote an active or incomplete item

**>** - A collapsed item. This indicates that there are nested elements under this item that are currently hidden

**x** - A completed item. This symbol indicates that the task is done

**@mark** - An annotation or label that can be added to an item for emphasis or additional information
