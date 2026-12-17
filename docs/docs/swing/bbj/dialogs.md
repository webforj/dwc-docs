# Dialogs and focus :id=dialogs-and-keyboard-focus

Use the [Delivery form](swing/bbj/delivery.md) to try a confirmation message and adjust the focus outline of the email field.

## BBj messages :id=show-a-message-in-bbj

Use `MSGBOX` to confirm that the delivery address was saved.

```bbj
result = MSGBOX("Delivery address saved.", 64, "Delivery address")
```

BBj opens the message with an information icon and an **OK** button. BBj returns the user’s choice to the program when the message closes. When you select DWC in [BBj setup](swing/bbj/setup.md), the message box uses the theme automatically. [BASIS MSGBOX reference](https://documentation.basis.cloud/BASISHelp/WebHelp/commands/bbj-commands/msgbox_function_bbj.htm).

## Keyboard focus :id=keep-a-keyboard-outline-visible-at-the-edge-of-a-form

Move through the delivery form with Tab and Shift+Tab. The focus outline normally sits outside the focused control. A viewport or a tightly placed neighboring control can cover its edge. To keep the whole outline within the email field, set the property on that field.

```bbj
email!.putClientProperty("dwc.focusRing", "inside")
```

Check the first and last controls in a scroll pane, then try again after scrolling. The individual control setting takes precedence over the application setting. With a fixed-coordinate BBj form, also reserve room below the edit box for its helper text and validation message.
