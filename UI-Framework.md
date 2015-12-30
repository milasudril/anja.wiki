# Ownership and object lifetime

Ownership in the UI framework is thought to be the user. To implement this, UI widgets are always created through a 
static member function `XXX::create`, that returns a pointer to the newly created widget. When a component is to be destroyed the function `XXX::destroy` is called, which makes the component commit suicide.

A custom UI component is created as pure composition. For resource management to work properly, they are always "slaves" to some kind of `GuiContainer`. The definition of a slave is that it will be killed together with its master. When it is killed, it *must* release itself from its master. It should also kill all children of its master, but *must not* kill its master.