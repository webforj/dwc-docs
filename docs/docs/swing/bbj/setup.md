# BBj setup :id=set-up-the-theme-in-enterprise-manager

?> **The DWC Look and Feel is in beta.** If a WebUI control looks or behaves differently than expected, or a feature is missing, please report it. Include your BBj version and the steps to reproduce the issue.

Starting with version **26.10**, BBj ships with the DWC Look and Feel JAR. Select the theme for your WebUI application in Enterprise Manager. You don’t need to download a JAR or change your BBj program.

<span id="use-a-program-you-already-have"></span><span id="_2-create-the-client-classpath"></span>

## WebUI settings :id=choose-a-theme-for-an-existing-webui-application

In Enterprise Manager, open **Web → App Deployment → Applications** and select your application. Under **WebUI → Look and Feel**, enter the full class name for the theme you want.

| Theme | Look and Feel |
| --- | --- |
| DWC Light | `com.basis.dwc.swing.laf.DwcLookAndFeel` |
| DWC Dark | `com.basis.dwc.swing.laf.DwcDarkLookAndFeel` |

Enter just the class name in this field. Save the application and open a new WebUI session.

## Check the theme

Open a form with a text field and a button. Press Tab to move between controls and check that the focus outline follows the selection. The example below shows DWC Light in WebUI.

<img src="./swing/files/bbj-initial.png" width="386" alt="Delivery address window in DWC Light">

Try the [Delivery form](swing/bbj/delivery.md) to see a primary button and input validation, or [customize the appearance](swing/bbj/themes.md) of your own application.
