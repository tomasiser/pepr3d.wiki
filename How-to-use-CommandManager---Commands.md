# Tutorial on CommandManager
**CommandManager** handles actions that happen to a target in a way that makes them undo-able. To allow that, all edits to the target must happen through execution of *Commands*

## Setting up a CommandManager with a target
Using a **CommandManager** with a custom class is simple. Just create a `CommandManager`instance with your class as its target.
```c++
 // Your class that you want to change through the command manager.
class Geometry {...};
Geometry myGeometry{};

// Create CommandManager that will do edits to our Geometry instance as its target
CommandManager<Geometry> cm(myGeometry);
```

To allow the **CommandManager** to work with a target, it must be able to save and restore it's state. This is done via two methods:
```c++
class Geometry {
public:
    GeometryState saveState() const;
    void loadState(const GeometryState&);
};
```

Here `GeometryState` can be any type of your choice. As long as you are able to save and restore all the state you need, CommandManager doesn't care. Both of these methods must be implemented on the target to allow **CommandManager** to work.

## Changing the target through commands
All changes that happen to the target must happen through the **CommandManager** via the use of Commands. To be able to do any changes at all, you must create your own commands:
```c++
// All your commands will derive the CommandBase
// specialized by the type of your target:
class MyCommand: public CommandBase<Geometry> {

    // Set a description for your command
    std::string_view getDescription() const override { return "My command description"; }

protected:
    // Will be called when CommandManager wants to apply this command on target
    void run(IntegerState& target) const override {

    // Do some change to the target
    // Your code goes here :)
    }
}
```
All changes to the target should happen only in the `run()` method. There is no need to store a pointer to the target or volatile data inside the command. The command should produce consistent results when being used a target with the same state.

