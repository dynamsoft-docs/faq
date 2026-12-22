Use the Customer Portal on a computer with internet access to register each offline device. You'll need the device's unique identifier (UUID) to get its license key.

## 1. Activate the license for offline use

Sign in to the [Customer Portal](https://www.dynamsoft.com/customer/license/fullLicense) and go to **Order** → **Full License**. Find your **License Item** and click **Activate**.

![Activate button next to the license item]({{site.assets}}license/activate.png)

Under **License Server Type**, select **No License Server. Register Offline Device(s) Manually.** Then click **Activate**.

![Activate License form with manual offline registration selected]({{site.assets}}license/offline-activate.png)

> [!NOTE]
> The **Connect to Dynamsoft's License Server** option requires each device to connect over the internet to Dynamsoft's license server hosted on Amazon Web Services (AWS).

## 2. Get the offline device's UUID

On the **License Details** page, click **Add Device** under **Registered Devices**. How you get the UUID depends on the device's platform.

### Windows and Linux

In the dialog, download the GenerateUUID tool for your device's operating system and processor.

![Add Device button and GenerateUUID downloads for Windows, Linux x64, and Linux arm64]({{site.assets}}license/add-device.png)

Transfer the tool to the **offline device** and run it there:

- **Windows:** Open Command Prompt in the folder containing the tool and run `GenerateUUID.exe`.
- **Linux (x64 or arm64):** Extract the archive and open a terminal in the extracted folder. Run `chmod u+x GenerateUUID`, then `./GenerateUUID`.

Copy the UUID from the output. For example, if the tool prints `SoftbindUUID:230e089a-7dc3-4caa-9c77-f7cc6d567f9b`, copy only `230e089a-7dc3-4caa-9c77-f7cc6d567f9b`.

> [!NOTE]
> You can also get the UUID with the Python SDK. Call [`LicenseManager.get_device_uuid`](https://www.dynamsoft.com/capture-vision/docs/server/programming/python/api-reference/license/license-manager.html?product=dbr&lang=python#get_device_uuid) on the offline device before initializing the license. If your application uses a custom license cache path, set that path first.
>
> ```python
> # If you installed dynamsoft_capture_vision_bundle, import from that package instead.
> from dynamsoft_barcode_reader_bundle import LicenseManager
>
> error_code, error_message, uuid = LicenseManager.get_device_uuid(1)
> if error_code != 0:
>     raise RuntimeError(error_message)
> print(uuid)
> ```

### Android, iOS, and JavaScript

The GenerateUUID tool isn't available for these platforms. Before you start, [contact Dynamsoft](https://www.dynamsoft.com/contact/) to confirm that your license supports manual offline registration on your platform.

If it does, get the UUID by calling `LicenseManager.getDeviceUUID` in your app on the offline device. See the API reference for [Android](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/android/api-reference/license/license-manager.html#getdeviceuuid), [iOS](https://www.dynamsoft.com/capture-vision/docs/mobile/programming/ios/api-reference/license/license-manager.html#getdeviceuuid), or [JavaScript](https://www.dynamsoft.com/capture-vision/docs/web/programming/javascript/api-reference/license/license-manager.html#getdeviceuuid).

## 3. Register the device and set the license

1. Return to the **Add Device** dialog in the Customer Portal. Enter the **UUID** and **Device Name**, then click **Submit**.
2. Under **Registered Devices**, copy the **Authorization String** for that device. This string is the device's license key.
3. Use the key in your application as described in {{ include.license_setup_links }}.

> [!NOTE]
> If multiple user accounts share a license on the same device, move the `.Dynamsoft` folder to a shared location, such as `/home/shared/.Dynamsoft`. Give every account that runs the SDK **read and write access** to the folder and its contents. Otherwise, license initialization can fail because the SDK can't read or update the license cache.
>
> In each application, set the license cache path to the **parent directory** before initializing the license. In Python, use [`LicenseManager.set_license_cache_path`](https://www.dynamsoft.com/capture-vision/docs/server/programming/python/api-reference/license/license-manager.html?product=dbr&lang=python#set_license_cache_path):
>
> ```python
> # If you installed dynamsoft_capture_vision_bundle, import from that package instead.
> from dynamsoft_barcode_reader_bundle import LicenseManager
>
> error_code, error_message = LicenseManager.set_license_cache_path("/home/shared")
> if error_code != 0:
>     raise RuntimeError(error_message)
> ```
