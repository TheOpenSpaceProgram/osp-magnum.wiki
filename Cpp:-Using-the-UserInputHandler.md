The UserInputHandler generalizes user input across all input devices into a single interface, through registering named "controls." It leverages boolean expressions for flexibility to support different kinds of key combinations.

UserInputHandler has no dependencies on OSP, and can be reused for other projects.

TODO: this class still needs some work.

## Registering button controls

Register [M] for "move", [Ctrl+Z] for "undo", [Ctrl+Shift+Z] or [Ctrl+Y] for "redo".

```cpp

void config(osp::UserInputHandler &rUIH, int device)
{
    using namespace osp;

    using Key = OSPMagnum::KeyEvent::Key;
    using VarOp = ButtonVarConfig::VarOperator;
    using VarTrig = ButtonVarConfig::VarTrigger;

    rUIH.config_register_control("move", false,
            {{device, (int) Key::M, VarTrig::PRESSED, false, VarOp::OR}});

    // includes an inverted LeftShift to not trigger for ctrl+shift+z
    rUIH.config_register_control("undo", false,
            {{device, (int) Key::LeftCtrl, VarTrig::HOLD, false, VarOp::AND},
             {device, (int) Key::LeftShift, VarTrig::HOLD, true, VarOp::AND},
             {device, (int) Key::Z, VarTrig::PRESSED, false, VarOp::OR},

    rUIH.config_register_control("redo", false,
            {{device, (int) Key::LeftCtrl, VarTrig::HOLD, false, VarOp::AND},
             {device, (int) Key::LeftShift, VarTrig::HOLD, false, VarOp::AND},
             {device, (int) Key::Z, VarTrig::PRESSED, false, VarOp::OR},
             {device, (int) Key::LeftCtrl, VarTrig::HOLD, false, VarOp::AND},
             {device, (int) Key::Y, VarTrig::PRESSED, false, VarOp::OR}});
}

```

## Getting control handles

TODO

## Feeding device events

TODO