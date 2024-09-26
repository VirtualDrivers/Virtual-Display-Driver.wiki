1. Download the latest version from the releases page, and extract the contents to a folder.
2. Copy option.txt or for the beta vdd_settings.xml, to C:\IddSampleDriver\option.txt before installing the driver (important!).
3. Right click and run the *.bat file as an Administrator to add the driver certificate as a trusted root certificate.
4. Don't install the inf. Open device manager, click on any device, then click on the "Action" menu and click "Add Legacy Hardware".
5. Select "Add hardware from a list (Advanced)" and then select Display adapters
6. Click "Have Disk..." and click the "Browse..." button. Navigate to the extracted files and select the inf file.

You are done! Go to display settings to customize the resolution of the additional displays. These displays show up in Sunshine, your Oculus or VR settings, and should be able to be streamed from.

You can enable/disable the display adapter to toggle the monitors.

Ps. Make sure that options.txt is accessible for the system at C:\IddSampleDriver\option.txt or the installation will fail.
This is changed within the beta, if the files are not accessible then the driver will load the pre-built fallbacks