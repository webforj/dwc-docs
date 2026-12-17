# Dialogs and focus :id=dialogs-and-keyboard-focus

In the [Delivery form](swing/java/delivery.md), you can use a dialog for confirmation and adjust the focus outline of the email field.

## Swing dialog headers :id=give-swing-dialogs-the-dwc-header

For dialogs created by your Java Swing application, install the DWC Look and Feel and set this preference before creating the dialog.

```java
JDialog.setDefaultLookAndFeelDecorated(true);
```

<img src="./swing/files/delivery-dialog.png" width="370" alt="A dark DWC confirmation dialog asking Discard your changes with Yes and No actions">

For a confirmation, give the dialog an owner from the active window so it opens with the right form. Treat closing the window like cancelling when the program is about to discard an edit. Standard Swing option panes retain their usual return values.

## Background blur :id=blur-the-owner-of-a-java-swing-dialog

The Delivery form can open a confirmation when the email field has a value. The Save button identifies the window to blur while the modal dialog is open.

```java
import com.basis.dwc.swing.laf.DwcLookAndFeel;
import javax.swing.JDialog;
import javax.swing.JOptionPane;

if (!missing) {
  JOptionPane message = new JOptionPane("Delivery address saved.", JOptionPane.INFORMATION_MESSAGE);
  JDialog dialog = message.createDialog(save, "Delivery address");
  dialog.getRootPane().putClientProperty(DwcLookAndFeel.BLURRED, true);
  dialog.setVisible(true);
  dialog.dispose();
}
```

For a dialog that should leave the owner fully visible, the **dwc.backdrop** property accepts false. The program still controls when the dialog opens, what its buttons do and when it closes. [Application motion settings](swing/java/themes.md).

## Keyboard focus :id=keep-a-keyboard-outline-visible-at-the-edge-of-a-form

Move through the delivery form with Tab and Shift+Tab. The focus outline normally sits outside the focused control. A viewport or a tightly placed neighboring control can cover its edge. To keep the whole outline within the email field, set the property on that field.

```java
import com.basis.dwc.swing.laf.FocusRing;

email.putClientProperty(DwcLookAndFeel.FOCUS_RING, FocusRing.INSIDE);
```

Check the first and last controls in a scroll pane, then try again after scrolling. The individual control setting takes precedence over the application setting.
