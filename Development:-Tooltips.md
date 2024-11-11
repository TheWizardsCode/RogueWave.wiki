To add tooltips to a UI element follow these steps:

* Ensure there is a `RW_TooltipManager` in the scene
* Create a Tooltip Style prefab that defines the style of the tooltip and any dynamic fields
![image](https://github.com/user-attachments/assets/6e8eb7ec-44e4-457c-a928-845bb44f8dbd)
![image](https://github.com/user-attachments/assets/6e948864-2e05-4b63-a66c-5606faa478fe)
* Add a `Tooltip Trigger` component to the element you want a tooltip on
  * Tooltip Style: The one created above
  * Body Text: as needed
  * Tip Position: MouseBottomRightCorner
  * Min Text Width: 200
  * Max Text Width: 300

![image](https://github.com/user-attachments/assets/716f4726-535e-4771-8b15-3754c9155c87)

# Auto-Updating Body Text

You can automatically update fields based on text fields in the UI.

* Add an `AutoUpdateTooltipFields` component
* Add IDs for the fields
* Add text or TextMeshPro fields with the content to place in these fields
* Add fields to the body text of the `Tooltip Trigger` component
* Set the content of the dynamic fields in the `Tooltip Trigger` to `<link id="My_ID">Dummy Text</link>