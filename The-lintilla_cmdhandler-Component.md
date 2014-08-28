![](https://github.com/ERNICommunity/lintilla-embedded/wiki/pictures/lintilla_cmdhandler_classdiagram.png)

# CmdSequence
* holds the root element of a single linked list, containing an arbitrary amount of Cmd objects
* is able to attach and detach a particular element to/from the Cmd list
* is able to traverse over the elements of the Cmd list, in forward direction only (single linked list)
* can be started and stopped, on start the first command in the list will be executed, then the second and so on, until to the last
* waits the time until the next command is started by using a timer, time value read from current command object

# Cmd
* is an abstract class encapsulating a robot move command
* the abstract method execute() has to be implemented by the specific command implementations
* knows its name
* stores the duration of the move operation
* note: the commands shall be created by a command factory (i.e. based on the Factory Method pattern), to be defined later on

# CmdAdapter
* is an interface defining all the callbacks triggering the real move actionsthe application using the
* lintilla_cmdhandler component has to realize an specific implementation and attach it to the CmdSequence object.

# CmdSequenceTimerAdapter
* is the concrete command sequence’s timer adapter realization
* handles the timer expiry callback, which basically triggers the sequence’s next command execution