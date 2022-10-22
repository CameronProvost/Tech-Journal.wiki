1. Open the Group Policy Management console and select "Create a GPO in this domain, and Link it here..."
2. name the new GPO and select edit.
3. Navigate to User Configuration -> Preferences -> Windows Settings -> Drive Maps
4. Select Drive Maps and create a new Mapped Drive.
5. In the general tab select the location of the drive and add a name and drive letter.
6. Select the common tab and click Item-level targeting
7. Select the OU or group to give access to this mapped drive.
8. Reboot to apply GPO and verify access through user in the applied group.

