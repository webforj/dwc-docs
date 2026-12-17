# Delivery form :id=try-the-delivery-address-form

<span id="_1-put-the-jar-and-program-on-the-server"></span>

This example uses a required email field and a primary Save button. To run it in a new WebUI application, save the following program as **Delivery.bbj** in a folder on the server that BBjServices can read.

[Delivery.bbj](../files/Delivery.bbj ':include :type=code bbj')

<span id="_3-register-your-webui-application"></span>

## Deploy in WebUI

In Enterprise Manager, check that **Web → App Deployment → Global Settings** allows WebUI deployment. Under **Web → App Deployment → Applications**, add an application with these settings.

| Setting | Value |
| --- | --- |
| Application Name | An unused name, such as `delivery-guide` |
| Program File | The full server path to **Delivery.bbj** |
| Working Directory | The folder containing **Delivery.bbj** |
| Classpath | `bbj_default` |
| Program Arguments | Leave empty |
| WebUI App Enabled | Enabled |
| WebUI → Look and Feel | `com.basis.dwc.swing.laf.DwcLookAndFeel` |

<span id="_4-open-the-deployment-you-created"></span>

Save the application. In the [application list](https://documentation.basis.cloud/BASISHelp/WebHelp/em/web/EM_W_AD_Applications.htm), select its name and open the **WebUI URL** under **Application Launch Details**.

## Test validation

The **Delivery address** window opens with an empty email field.

<img src="./swing/files/bbj-initial.png" width="386" alt="BBj WebUI delivery form with the empty email field above Save">

Press **Save** with the field empty. The input keeps its height and **Enter a delivery email.** appears beneath it. Enter an address and press **Save** again to see **Delivery address saved.**

<img src="./swing/files/bbj-invalid.png?v=f4d37907a8" width="386" alt="WebUI delivery form after saving an empty field, with the instruction Enter a delivery email">

<img src="./swing/files/bbj-saved.png?v=11943d8145" width="386" alt="WebUI delivery form after saving a filled field, with the confirmation below the button">

## Customize the form

[Change colors and fonts](swing/bbj/themes.md), [style individual controls](swing/bbj/client-properties.md) or [configure dialogs and focus](swing/bbj/dialogs.md).
