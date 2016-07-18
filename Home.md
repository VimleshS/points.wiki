
Typically the **Command pattern** is used to make an object out of what needs to be done -- to take an operation and its arguments and wrap them up in an object to be logged, held for undo, sent to a remote site, etc. There will tend to be a large number of distinct Command objects that pass through a given point in a system over time, and the Command objects will hold varying parameters describing the operation requested.

The **Strategy pattern**, on the other hand, is used to specify how something should be done, and plugs into a larger object or method to provide a specific algorithm. A Strategy for sorting might be a merge sort, might be an insertion sort, or perhaps something more complex like only using merge sort if the list is larger than some minimum size. Strategy objects are rarely subjected to the sort of mass shuffling about that Command objects are, instead often being used for configuration or tuning purposes.

Both patterns involve factoring the code and possibly parameters for individual operations out of the original class that contained them into another object to provide for independent variability. The differences are in the use cases encountered in practice and the intent behind each pattern.


The difference between **Command and Observer** is less in structure (in fact both look quite similar to **State/Strategy**), but in intention.
**Command** is used to model an action you need more to do with than just execute it now. You can hand commands around, remember them in a list to be able to do them again in the correct order, you can add an undo action etc. pp.
**Observer** is used when the Observable needs to notify other objects about certain events, but doesn't know *which* objects to notify.
Imagine an editor with undo/redo menu entries. Every time you select the menu entry, some action should took place, but you don't want the menu to be coupled to those actions. So you use the Observer pattern to notify the action every time the menu item is choosen by the user.
The editor probably also holds a list (or stack) of things the user has done to the document. Now if the UndoManager gets notified that the undo menu entry got selected, it can get the last Command from the stack and tell it to undo itself. Next time the menu entry is choosen, it will do the same to the *next* Command on the stack, etc.
