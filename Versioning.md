#CQRS and Event Sourcing

We have just learned about CQRS and Event Sourcing, and believe this is the design paradigm needed for EnviroData versioning (due to the audit log paradigm). The remainder of this article is not necessarily complete, so be warned!

# Discussion

The goal of versioning data is to track all changes made to the data, allowing auditing of changes and for non-linear multi-level undo to be done. Hence all commands executed on the database should a) be persisted, and b) implement both Do() and UnDo() functions. For Do() functions, only **inserts** are allowed on versioned entities (no **updates**).

An approach to managing revisions would be to track actions on **core** objects. For this project, the core objects would be Project/Facility > Site > Sample > Measurement.

## Design Pattern References:
* CQRS and Event Sourcing: https://www.youtube.com/watch?v=JHGkaShoyNs http://www.infoq.com/news/2014/09/greg-young-event-sourcing
* Command design pattern for multi-level undo: http://en.wikipedia.org/wiki/Command_pattern
* Memento design pattern: http://en.wikipedia.org/wiki/Memento_pattern 
* Temporal Patterns: http://martinfowler.com/eaaDev/timeNarrative.html

## Database Design Option 1: Full History Tree Traversal

In this design, new versions are created by inserting a new record and creating a parent/child link from between the records. The entry point is always the oldest record and the full link has to be traversed to reach the latest version.

![](https://cloud.githubusercontent.com/assets/4367787/7824524/61246752-03b8-11e5-9170-932d21a550d3.jpg)

### Option 1 Advantages

* Minimum data duplication

### Option 1 Disadvantages

* Traversal overhead (depending on history size)


## Database Design Option 2: Revision Snapshots

In this design, new versions are created by inserting a new record and creating a parent/child link from between the records. The new entry point is the newest record and the full link has to be traversed to reach the oldest version. New snapshots are created each time thus resulting in major data duplication.

![](https://cloud.githubusercontent.com/assets/4367787/7824590/f79e9c0c-03b8-11e5-9ccd-081f04c53f31.jpg)

### Option 2 Advantages

* Fast query (No traversal overhead)

### Option 2 Disadvantages

* Data duplication

# Conclusion

Pending.