# Appearance :id=appearance-and-motion

The [Delivery address form](swing/bbj/delivery.md) uses blue for the Save button. Set a theme token to change all primary actions, or use a [client property](swing/bbj/client-properties.md) to style one control.

## Primary color :id=set-the-primary-color

The primary color controls the appearance of primary actions, selections and focus outlines. This version of the Delivery form sets `--dwc-color-primary-seed` to violet. The Save button uses that color because its theme is `PRIMARY`.

```bbj
use com.basis.dwc.swing.laf.DwcLookAndFeel

primaryColor! = new java.awt.Color@(117, 67, 188)
DwcLookAndFeel@.setToken("--dwc-color-primary-seed", primaryColor!)
```

The override also applies when you switch palettes. Clear it to restore the default color.

```bbj
DwcLookAndFeel@.setToken("--dwc-color-primary-seed", null())
```

## Color settings :id=choose-a-color-at-the-right-level

| Goal | Choose |
| --- | --- |
| Set the application’s primary color | Set the primary seed. Other semantic colors, such as danger, retain their own palette. |
| Change a semantic color throughout the application | Set its seed, for example **--dwc-color-danger-seed** for danger. |
| Change one family of controls | Set its component token, for example **--dwc-button-background**. Check the result in both palettes. |
| Emphasize one action | Give that button the primary theme. [Style the Save button](swing/bbj/client-properties.md). |

## Fonts :id=choose-a-font

The theme includes Inter Regular and SemiBold. To use the platform font family, set the font token on the client.

```bbj
use com.basis.dwc.swing.laf.DwcLookAndFeel

DwcLookAndFeel@.setToken("--dwc-font-family", "system-ui")
```

Changing fonts can change the width of a label and the height of a field. On a fixed-size BBj form, check that the longest label and validation message fit those dimensions.

## Motion :id=motion-and-reduced-motion

Animations are on by default. To turn them off, set the following JVM option before starting the application.

In Enterprise Manager, select your application under **Web → App Deployment → Applications**. Add this entry under **WebUI → Java Arguments**, save and open a new session.

```text
-Dcom.basis.dwc.swing.laf.animations=false
```

Tabs and switches now change immediately. Remove the option and restart the application to restore motion.

## BBj controls :id=which-appearance-settings-belong-to-bbj

| What you are changing | Where to make the change |
| --- | --- |
| Window title and outer frame in a WebUI session | WebUI supplies the frame. Set the title when creating the BBj window. |
| Position, width or height on a BBj form | Set the dimensions in the BBj program. Changing the font or expanse can change the space a control needs. |
| BBj grid density | Set the row height and bounds through the BBj grid. |
| Placeholder color in a BBj input | Set the placeholder color on the BBj input itself. |
| BBj menu-button arrow or the close icon on a BBj tab | BBj draws these details. Applying the theme to the surrounding form preserves their BBj appearance. |
