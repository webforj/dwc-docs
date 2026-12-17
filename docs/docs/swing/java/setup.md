# Java Swing setup :id=install-the-theme-in-java-swing

?> **The DWC Look and Feel is in beta.** Please report missing features or unexpected behavior in Swing components. Include your JDK and theme versions and, if possible, a small example that reproduces the issue.

For a Java Swing application, you’ll need JDK 21 or later. Download the **Theme JAR** from [Downloads](swing/java/downloads.md). It includes both palettes and the Inter fonts.

## Add the theme :id=install-the-theme-in-an-existing-program

Add `dwc-swing-laf.jar` to your application’s classpath. Import the light theme and the Swing classes used to select it.

```java
import com.basis.dwc.swing.laf.DwcLookAndFeel;
import javax.swing.UIManager;
import javax.swing.UnsupportedLookAndFeelException;
```

On the Swing event dispatch thread, select DWC Light before creating the first window or any of its controls.

```java
try {
  UIManager.setLookAndFeel(new DwcLookAndFeel());
} catch (UnsupportedLookAndFeelException e) {
  throw new IllegalStateException(e);
}
```

If your application uses Java modules, put the JAR on the module path and require **com.basis.dwc.swing.laf**.

## Dark mode :id=start-in-dark-mode

Replace the light-theme import with this one. Keep the two Swing imports above.

```java
import com.basis.dwc.swing.laf.DwcDarkLookAndFeel;
```

Inside the same `try` block, select DWC Dark.

```java
UIManager.setLookAndFeel(new DwcDarkLookAndFeel());
```

Preview both palettes in [Order Desk](swing/java/order-desk.md), a standalone Swing demo with a table, an order editor and a live palette selector.

Try the [Delivery form](swing/java/delivery.md) to see a primary button and input validation, or [customize the appearance](swing/java/themes.md) of your own application.
