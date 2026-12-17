# Client properties

Use client properties to style one control at a time. In the [Delivery address form](swing/java/delivery.md), they give the email field a label, highlight Save and show validation feedback.

## Labels and buttons :id=label-a-field-and-emphasize-an-action

Set these properties after creating the text field and button.

```java
email.putClientProperty(DwcLookAndFeel.LABEL, "Delivery email");
email.putClientProperty(DwcLookAndFeel.REQUIRED, true);
save.putClientProperty(DwcLookAndFeel.THEME, ButtonTheme.PRIMARY);
```

The required marker tells the reader what to enter. Your program still decides whether to accept the value.

## Validation :id=validate-when-the-user-presses-save

The action in this form checks for a blank value. On failure it applies the invalid appearance and puts the correction underneath the field. On success it clears both and updates a separate status label. A production program can perform its own address checks or persistence in that success branch.

```java
boolean missing = email.getText().isBlank();
email.putClientProperty(DwcLookAndFeel.INVALID, missing);
email.putClientProperty(DwcLookAndFeel.HELPER_TEXT,
    missing ? "Enter a delivery email." : "");
status.setText(missing ? " " : "Delivery address saved.");
window.pack();
```

## Property reference :id=find-the-property-for-another-control

Use the property keys below with `JComponent.putClientProperty`. The examples use the corresponding constants on `DwcLookAndFeel`.

| Field or action key | Value and use |
| --- | --- |
| dwc.label | Text above the input. |
| dwc.placeholder | Short hint inside an empty input. It disappears when the user enters a value. |
| dwc.helperText | Text below the input, including a validation message. |
| dwc.required | Boolean. Marks the label as required. |
| dwc.invalid | Boolean. Shows or clears the invalid state. |
| dwc.theme | ButtonTheme on buttons, including primary and outlined danger. Use Theme on controls such as sliders or combo boxes. |
| dwc.expanse | Expanse.XSMALL, SMALL, MEDIUM, LARGE or XLARGE. Changes preferred control size. |
| dwc.focusRing | Inside or outside focus outline. [Fit the outline to the available space](swing/java/dialogs.md). |

| Selection controls, tables and trees | Value and use |
| --- | --- |
| dwc.switch | Boolean. Draw a check box or radio button as a switch and keep its selection model. |
| dwc.indeterminate | Boolean. Show a mixed state on an unchecked check box. |
| dwc.readOnly | Boolean. Prevent user changes on option controls, lists, combo boxes and spinners. |
| dwc.checkboxSelection | Boolean. Add a checkbox selection column to a Swing table in a scroll pane. |
| dwc.striped | Boolean. Alternate table row backgrounds or add stripes to a progress bar. |
| dwc.bordersVisible | A set of TableBorder values. Choose AROUND, ROWS or COLUMNS for a Swing table. |
| dwc.connected | Boolean. Turn off branch connectors on a tree with false. |
| dwc.groupIconsVisible, dwc.leafIconsVisible | Booleans. Control branch and leaf icons independently. |

| Layout, navigation and feedback | Value and use |
| --- | --- |
| dwc.segment | Boolean. Present tabs as a segmented control. |
| dwc.borderless | Boolean. Hide the divider below the tab strip. |
| dwc.hideActiveIndicator | Boolean. Hide the active tab's indicator. |
| dwc.closable | Boolean. Put a close button on all tabs or override one tab on its content component. |
| dwc.surface | Surface.PANEL or Surface.RAISED for a panel background. |
| dwc.compact | Boolean. Remove a toolbar's outer padding. |
| dwc.filled, dwc.tooltipVisible | Booleans. Fill a slider up to its thumb or display its numeric value. |
| dwc.animated, dwc.animationPhase | Animate progress stripes, or supply a number from zero to one for a fixed position. |
| dwc.backdrop, dwc.blurred | Booleans on a dialog root pane. Control the tint or blur over the owner. |
| dwc.fileChooserView | FileChooserView.DETAIL or FileChooserView.GRID for the initial chooser layout. |
