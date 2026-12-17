# Appearance :id=appearance-and-motion

The [Delivery address form](swing/java/delivery.md) uses blue for the Save button. Set a theme token to change all primary actions, or use a [client property](swing/java/client-properties.md) to style one control.

## Primary color :id=set-the-primary-color

The primary color controls the appearance of primary actions, selections and focus outlines. This version of the Delivery form sets `--dwc-color-primary-seed` to violet. The Save button uses that color because its theme is `PRIMARY`.

```java
import com.basis.dwc.swing.laf.DwcLookAndFeel;
import java.awt.Color;

DwcLookAndFeel.setToken("--dwc-color-primary-seed", new Color(117, 67, 188));
```

<img src="./swing/files/delivery-violet.png" width="370" alt="Delivery form with a violet primary Save button">

The override also applies when you switch palettes. Clear it to restore the default color.

```java
DwcLookAndFeel.setToken("--dwc-color-primary-seed", null);
```

## Color settings :id=choose-a-color-at-the-right-level

| Goal | Choose |
| --- | --- |
| Set the application’s primary color | Set the primary seed. Other semantic colors, such as danger, retain their own palette. |
| Change a semantic color throughout the application | Set its seed, for example **--dwc-color-danger-seed** for danger. |
| Change one family of controls | Set its component token, for example **--dwc-button-background**. Check the result in both palettes. |
| Emphasize one action | Give that button the primary theme. [Style the Save button](swing/java/client-properties.md). |

## Fonts :id=choose-a-font

The theme includes Inter Regular and SemiBold. To use the platform font family, set the font token on the client.

```java
DwcLookAndFeel.setToken("--dwc-font-family", "system-ui");
```

Changing fonts can change the width of a label and the height of a field. Pack Swing windows after constructing their contents.

## Motion :id=motion-and-reduced-motion

Animations are on by default. To turn them off, launch the Delivery form with the following JVM option.

```sh
java -Dcom.basis.dwc.swing.laf.animations=false -cp dwc-swing-laf.jar Delivery.java
```

Tabs and switches now change immediately. Remove the option and restart the application to restore motion.
