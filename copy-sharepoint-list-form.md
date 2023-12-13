# Copy SharePoint List Form to New List

If you ever wanted to copy a SharePoint list form that was customized with Power Apps, you realized there is no simple way to achieve this.  These instructions will walk you through the process and leverage a PowerShell script to modify the form for the new list.

## Download the Existing Form Package

1. Create a directory where you will store the Power Apps solutions and the PowerShell Script.

2. Navigate to the list that has the customized form associated with it.

3. From the list you want to copy the form from, click on the settings (gear) icon in the top right of the page and select list settings.

![Screenshot of the list settings link in SharePoint.](assets/list-settings.png)

4. Copy the following information about this list in a text editor (_you will need these values later_):
    1. Id (from the URL _make sure to not include the %7B and %7D_)
    2. Name
    3. Web address

![Screenshot of the list properties in SharePoint.](assets/list-properties.png)

5. Click on **Form settings** link.

![Screenshot of the form settings link in SharePoint.](assets/list-form-settings-link.png)

6. Click on **See versions and usage** link.

![Screenshot of the form settings link in SharePoint.](assets/see-versions-and-usage.png)

7. Click on **Export package** button in the toolbar and download the zip file to the folder created in step1.  **NOTE:** If your browser didn't prompt you for a file location, you will need to manually move it from downloads to the folder created in step1.

![Screenshot of the form settings link in SharePoint.](assets/export-package-button.png)

8. On this page:
    1. Specify a **Name** for the package
    2. Click on the **Update** link under **IMPORT SETUP** and change from **Update** to **Create as new**
    3. Click on the wrench under **ACTION** and change from **Update** to **Create as new**
    4. Click on the export button

![Screenshot of the export package screen.](assets/export-package.png)

## Create the New Form Package

9. Navigate to the list you want to associate the previously downloaded form with.

10. Click on the settings (gear) icon in the top right of the page and select list settings.

![Screenshot of the list settings link in SharePoint.](assets/list-settings.png)

11. Copy the following information about this list in a text editor (_you will need these values later_)
    1. Id (from the URL _*_make sure to not include the %7B and %7D_)
    2. Name
    3. Web address

![Screenshot of the list properties in SharePoint.](assets/list-properties.png)

12. Download Copy-SPListForm.ps1(https://github.com/goodjohnscott/powerx-utilities/raw/main/copy-sharepoint-list-form/Copy-SPListForm.ps1) to the folder created in step 1.  **NOTE:** If your browser didn't prompt you for a file location, you will need to manually move it from downloads to the folder created in step 1.

13. Open Move-SPForm.ps1 in a text editor and modify the following lines.
    1. Line 2 with the Id of the list you want to move the customized form from (from step 4.i).
    2. Line 3 with the name of the list you want to move the customized form from (from step 4.ii).
    3. Line 4 with the web addres of the list you want to move the customized form from (from step 4.iii).
    4. Line 7 with the Id of the list you want to move the customized form to (from step 11.i).
    5. Line 8 with the name of the list you want to move the customized form to (from step 11.ii).
    6. Line 9 with the web address of the list you want to move the customized form to (from step 11.iii).
    7. Line 12 with the name of the downloaded package (step 7).
    8. Line 15 with the name of the new package to create (step 8).

14. Open PowerShell and navigate and change the working path to the folder created in step 1.

15. Run the following command in the PowerShell window **./Move-SPForm.ps1**

## Associate the New Form Package with the List

16. Navigate to Power Apps

17. Click on **Import canvas app** button in the toolbar.

![Screenshot of the import canvas app button in Power Apps.](assets/import-canvas-app.png)

18. Click on the **Upload** button and specify the new package (from step 13.viii).

![Screenshot of the upload button in Power Apps.](assets/upload-package.png)

19. Once uploaded, click on the **Import** button.

![Screenshot of the import package button in Power Apps.](assets/import-package.png)