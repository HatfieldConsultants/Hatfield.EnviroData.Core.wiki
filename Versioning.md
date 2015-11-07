#EnviroData Versioning Goals

The goals of EnviroData's Versioning system are as follows:
* allow all changes to datasets to be tracked (and migrated) back to previous states (provenance). In particular, quality assurance changes can be rolled-forward, and rolled-back.
* keep an audit record of changes made to all datasets 

#CQRS and Event Sourcing

EnviroData's approach to Versioning is linked to the [Event Sourcing architecture](http://codebetter.com/gregyoung/2010/02/20/why-use-event-sourcing/). Benefits of event sourcing (as stated by [others](https://msdn.microsoft.com/en-us/library/jj591559.aspx)) include:
* Audit trail. Events are immutable and store the full history of the state of the system. As such, they can provide a detailed audit trail of what has taken place within the system.
* Integration with other subsystems. Events provide a useful way of communicating with other subsystems. Your event store can publish events to notify other interested subsystems of changes to the application's state. Again, the event store provides a complete record of all the events that it published to other systems.
* Deriving additional business value from the event history. By storing events, you have the ability to determine the state of the system at any previous point in time by querying the events associated with a domain object up to that point in time. This enables you to answer historical questions from the business about the system. In addition, you cannot predict what questions the business might want to ask about the information stored in a system. If you store your events, you are not discarding information that may prove to be valuable in the future.
* Production troubleshooting. You can use the event store to troubleshoot problems in a production system by taking a copy of the production event store and replaying it in a test environment. If you know the time that an issue occurred in the production system, then you can easily replay the event stream up to that point to observe exactly what was happening.
* Fixing errors. You might discover a coding error that results in the system calculating an incorrect value. Rather than fixing the coding error and performing a risky manual adjustment on a stored item of data, you can fix the coding error and replay the event stream so that the system calculates the value correctly based on the new version of the code.
* Testing. All of the state changes in your aggregates are recorded as events. Therefore, you can test that a command had the expected effect on an aggregate by simply checking for the event.
* Flexibility. A sequence of events can be projected to any desired structural representation.

#Event Sourcing and ODM2

Our approach to implementing Event Sourcing in EnviroData is nuanced by the fact that our chosen schema ([ODM2](http://www.odm2.org)) already implements the idea of "[Actions](https://github.com/ODM2/ODM2/blob/master/doc/ODM2Docs/core_actions.md)". For the ODM2 Action entity, the ODM2 documentation states:

>  In ODM2, the Actions entity is used to encode information about activities or actions that are performed in the process of making observations. 

To merge the ideas behind Event Sourcing and ODM2 Actions, we have decided in EnviroData to extend the idea of ODM2 Actions to not just encode information about observations, but also to encode information about the processing and quality assurance of the observations. This means that we will be encoding the events that our EnviroData applications are generating as ODM2 Actions.  

To encode the events that our EnviroData application will generate as ODM2 Actions, we will be extending the "Action Type" controlled vocabulary ([listed here](http://vocabulary.odm2.org/actiontype/)) to point to our application "Events" as well.