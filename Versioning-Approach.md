# Discussion

The following designs were discussed and considered for implementing version control. The goal is to track all changes made to the data hence only **inserts** are allowed (no **updates**).

## Option 1: Full History Tree Traversal

In this design, new versions are created by inserting a new record and creating a parent/child link from between the records. The entry point is always the oldest record and the full link has to be traversed to reach the latest version.

![](https://cloud.githubusercontent.com/assets/4367787/7824524/61246752-03b8-11e5-9170-932d21a550d3.jpg)

### Option 1 Advantages

* Minimum data duplication

### Option 1 Disadvantages

* Traversal overhead (depending on history size)


## Option 2: Revision Snapshots

In this design, new versions are created by inserting a new record and creating a parent/child link from between the records. The new entry point is the newest record and the full link has to be traversed to reach the oldest version. New snapshots are created each time thus resulting in major data duplication.

![](https://cloud.githubusercontent.com/assets/4367787/7824590/f79e9c0c-03b8-11e5-9ccd-081f04c53f31.jpg)

### Option 2 Advantages

* Fast query (No traversal overhead)

### Option 2 Disadvantages

* Data duplication

# Conclusion

Pending.