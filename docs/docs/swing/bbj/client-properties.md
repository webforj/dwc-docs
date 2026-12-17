# Client properties

Use client properties to style one control at a time. In the [Delivery address form](swing/bbj/delivery.md), they give the email field a label, highlight Save and show validation feedback.

## Labels and buttons :id=label-a-field-and-emphasize-an-action

Set these properties after creating the edit box and button.

Use `putClientProperty` directly for text and Boolean values. For the button theme, use `@` to set the enum on the client.

```bbj
email!.putClientProperty("dwc.label", "Delivery email")
email!.putClientProperty("dwc.required", java.lang.Boolean.TRUE)
button! = cast(JComponent@, save!)
button!.putClientProperty("dwc.theme", ButtonTheme@.PRIMARY)
```

The required marker tells the reader what to enter. Your program still decides whether to accept the value. [BASIS client properties](https://documentation.basis.cloud/BASISHelp/WebHelp/bbjobjects/SysGui/bbjcontrol/BBjControl_putClientProperty.htm) · [Using client-side Swing objects in BBj](https://documentation.basis.cloud/BASISHelp/WebHelp/bbjobjects/assignment.htm).

## Validation :id=validate-when-the-user-presses-save

The action in this form checks for a blank value. On failure it applies the invalid appearance and puts the correction underneath the field. On success it clears both and updates a separate status label. A production program can perform its own address checks or persistence in that success branch.

The edit box uses fixed coordinates. Its normal height is 52 pixels for the label and input. Give it 26 more pixels when showing the validation message so the input keeps its height.

```bbj
missing = len(cvs(email!.getText(), 3)) = 0
if missing then
    email!.setSize(email!.getWidth(), 78)
    email!.putClientProperty("dwc.invalid", java.lang.Boolean.TRUE)
    email!.putClientProperty("dwc.helperText", "Enter a delivery email.")
    status!.setText("")
else
    email!.putClientProperty("dwc.invalid", java.lang.Boolean.FALSE)
    email!.putClientProperty("dwc.helperText", "")
    email!.setSize(email!.getWidth(), 52)
    status!.setText("Delivery address saved.")
endif
```

<img src="./swing/files/bbj-invalid.png?v=f4d37907a8" width="386" alt="The BBj WebUI input keeps its height with Enter a delivery email shown below it">

## Property reference :id=find-the-property-for-another-control

These properties apply to the edit box and button in **Delivery.bbj**. BBj controls that draw their own content can handle appearance differently. [BBj appearance settings](swing/bbj/themes.md?id=which-appearance-settings-belong-to-bbj).

| Field or action key | Value and use |
| --- | --- |
| dwc.label | Text above the input. |
| dwc.placeholder | Short hint inside an empty input. It disappears when the user enters a value. |
| dwc.helperText | Text below the input, including a validation message. |
| dwc.required | Boolean. Marks the label as required. |
| dwc.invalid | Boolean. Shows or clears the invalid state. |
| dwc.theme | `ButtonTheme@.PRIMARY` or `ButtonTheme@.OUTLINED_DANGER` on a button. |
| dwc.expanse | Preferred size, from `Expanse@.XSMALL` to `Expanse@.XLARGE`. BBj still uses the bounds you give the control. |
| dwc.focusRing | Inside or outside focus outline. [Fit the outline to the available space](swing/bbj/dialogs.md). |
