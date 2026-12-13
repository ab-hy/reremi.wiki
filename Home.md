# Reremi WD Documentation

Reremi World Designer (Reremi WD) helps you organize fictional worlds, characters, relationships, family trees, and written lore. This guide describes version 2026.12.13.1.

## Contents

- [Getting started](#getting-started)
- [Worlds and navigation](#worlds-and-navigation)
- [Characters](#characters)
- [Relationships](#relationships)
- [Family trees](#family-trees)
- [Worldbase](#worldbase)
- [Formatting, links, and images](#formatting-links-and-images)
- [Saving, backups, and import](#saving-backups-and-import)
- [Settings](#settings)
- [Troubleshooting](#troubleshooting)

## Getting started

1. Open Reremi WD in a modern browser.
2. Use the **All Worlds** menu in the top bar and select **Add new world**. Enter a name and confirm.
3. Open **Characters** and use **+** to create your first character.
4. Add more characters, then use **Relationships**, **Family tree**, and **Worldbase** to develop your world.
5. Regularly export a `.rwd` backup from **Settings**.

The top bar contains the four main tabs, the world selector, and the settings button. On smaller screens, scroll horizontally through the tabs and character list if needed. Long content scrolls within its panel.

> **Important:** Your work is stored in this browser on this device. It is not automatically synchronized with other devices, browsers, or people. Clearing browser data can remove it. Keep separate `.rwd` backups.

## Worlds and navigation

Worlds group your material and help you focus on one setting at a time.

- Select a world in the top bar to show its characters, family trees, and Worldbase files.
- Select **All Worlds** to see material across worlds, including characters without an assigned world.
- Choose **Add new world** in the same menu, enter a unique name, and confirm.
- A new character is assigned to the currently selected world, or to **No world** when **All Worlds** is selected. You can change this in the character editor.
- A new family tree is associated with the selected world; if **All Worlds** is selected, it initially has no assigned world.
- To create a Worldbase file, you need at least one world. If **All Worlds** is selected, you will be asked which world should contain the file.

Relationships are shown when both connected characters are visible under the current world filter. Selecting **All Worlds** is useful when looking for connections between characters from different worlds.

## Characters

### Create a character

1. Open **Characters** and click **+** or **Add a character**.
2. Enter a name and choose a world, if applicable.
3. Add a portrait, information, text, and files as needed.
4. Click **Save** to finish editing and return to the character view.

The character list appears on the left. Select a character to view it. Click its **i** button to see metadata.

### Edit or cancel

Select a character and click **Edit**. The editor provides:

- **Name** and **World**.
- **Change portrait** to choose an image from your device.
- **Information** rows for short title-and-value details, such as occupation or age. Use **+ Add** to create a row.
- A **Description** text box and additional named text boxes. Use the **+ Add** button below the text boxes to add one. Empty optional text boxes are removed when you save.
- **Additional resources** for files such as reference documents and images.
- **?** next to the edit heading for a formatting and link reference.

Click **Save** to finish. Click **Cancel** to restore the character's state from before the edit; canceling a newly created character removes that new character. The Description box is always retained and cannot be deleted.

### Text boxes and images

Write in **Description** or add text boxes for separate topics. Optional boxes have editable titles and can be removed with **Delete** after confirmation.

To insert an image into a text box, place the cursor where you want it, click **Insert image**, and choose an image. You can also paste an image into the text box. The editor inserts an image marker; keep that marker in the text to display the image. See [Formatting, links, and images](#formatting-links-and-images) for sizing and other syntax.

### Additional resources

1. In character edit mode, click **Add files** and select one or more files.
2. For each file, enter a name and an optional description, then click **Add file**.
3. Use **Open** or **Download** to access a resource. Use **Delete** in edit mode to remove it from the character.

The portrait and additional resources are different from images inserted into text boxes. Opening a resource may depend on the browser and the file type.

### Character metadata and deletion

Click **i** on a character card to see its name, world, creation and last-edited dates, portrait filename, and resource count.

To delete a character, select **Delete character** in that metadata window and confirm. This also removes the character from relationships and family trees. Export a backup first if you may need it later.

### Show a character's relationships

From a character's view, click **Show relationship chart**. Reremi WD opens **Relationships** and filters the connection list for that character. Click **Show all connections** to clear the filter.

## Relationships

The **Relationships** tab shows visible characters arranged in a circle, their connection lines, and a connection list. It is a shared relationship chart, not a collection of separately named editable maps.

### Add a connection

1. Make sure at least two characters are visible under the current world filter.
2. Open **Relationships** and click **Add connection**.
3. Choose two different characters and enter a connection name, such as `Friends` or `Rivals`.
4. Click **Add connection**.

The new line appears on the chart and the connection appears in the list. When **All Worlds** is selected, you can connect characters from different worlds.

### Explore and change connections

- Hover over a line to show its connection name. Hover over or focus a character to highlight its connections.
- Click a character on the chart to filter the list to its connections. Click the character again or use **Show all connections** to clear the filter.
- Edit the connection name in its list row and leave the field to apply the change. A name cannot be empty.
- Choose a color in the row to change the line color.
- Click **Remove** in the row to remove that connection.

Changes are saved to browser storage automatically. The relationship lines are connections between two characters; this view does not provide directional arrows or manually positioned flowchart nodes.

## Family trees

Family trees connect characters as ancestors and descendants. They are separate from the relationship chart.

### Create and edit a tree

1. Open **Family tree** and click **+** or **New family tree**.
2. Enter a unique tree name and click **Create tree**. A new tree opens in edit mode.
3. Click **Add a character** and choose the first character.
4. Click a character in the tree, choose **Add ancestor** or **Add descendant**, and select another character.
5. Repeat as needed, then click **Save**.

Each character can appear only once in a tree. The picker offers characters from the library, including characters in other worlds. Scroll within the tree area to see a large chart.

For an existing tree, select it and click **Edit** before changing it. Click **Cancel** to discard the current tree edits, or **Save** to keep them. Creating a tree creates the tree itself immediately; canceling its initial edits leaves the tree without those edits.

### Remove a member or delete a tree

In edit mode, use **Delete** on a tree member and confirm, then save the tree. The character remains in the character library. Removing a member also removes its connections and can remove other tree members that are left without a connection.

Click **i** beside a tree to see its name, member and connection counts, represented worlds, and member names. To delete the tree, use **Delete family tree** in that window and confirm. Deleting a tree does not delete its characters.

## Worldbase

Worldbase contains text files for lore, locations, history, notes, and other world information.

### Create and edit a file

1. Open **Worldbase** and click **+**.
2. If prompted, select a world.
3. Enter a title at the top of the file.
4. Click the text area to edit. Click outside it to return to the formatted preview.

Text and title changes are saved automatically in the browser. Use **Insert image** or paste an image while editing. Click **?** beside the Worldbase heading for available formatting syntax.

To follow a character or family-tree link, click the link in the formatted preview. Click elsewhere in the preview to edit the raw text.

### File metadata, worlds, and deletion

Click **i** beside a Worldbase file to see its name, assigned worlds, dates, and character count. Expand **Worlds** and check or uncheck worlds to change where the file appears. A file can belong to more than one world.

Use **Delete file** in the metadata window and confirm to remove a file. Links or embedded references to a deleted or renamed file may no longer work.

### World information

Each world has a generated **[world name] info** entry in Worldbase. Select it to see dates, characters, relationship and family-tree counts, Worldbase files and their word and character counts, and linked files. Click a linked filename to download it.

The generated information entry is not a Worldbase text file and is not included in the Worldbase file count. Linked files here include character resources and images inserted into character or Worldbase text.

## Formatting, links, and images

The **?** button in the character editor and the one in Worldbase show the syntax relevant to each editor. Enter the markers in edit mode; formatted results appear in character view or the Worldbase preview.

### Text formatting

| Type this | Result |
| --- | --- |
| `**bold**` | Bold |
| `//grayed out//` | Grayed-out text |
| `~~italic~~` | Italic |
| `__underline__` | Underlined text |
| `^^superscript^^` | Superscript |
| `))subscript((` | Subscript |

Headings use matching groups of backticks:

`````text
``Large heading``
```Smaller heading```
````Smallest heading````
`````

### Links and embedded Worldbase content

Use the exact name of the destination inside the markers:

| Type this | Where it works | Action |
| --- | --- | --- |
| `<@Character name>` | Character text and Worldbase | Opens a character |
| `<!Family tree name>` | Character text and Worldbase | Opens a family tree |
| `<<Worldbase file name>>` | Character text | Opens a Worldbase file |
| `>>Worldbase file name<<` | Character text | Displays the Worldbase file's text and images inside the character text |

Character and Worldbase names are matched exactly, including capitalization. Character and Worldbase references prefer a match in the relevant world; otherwise a unique match elsewhere is needed. Family-tree references require a unique matching name. If a target is missing or ambiguous, the app reports the problem instead of guessing. Update references after renaming their targets.

Embedded Worldbase content is taken from the file when the character is displayed. The markers remain visible in edit mode. Embedding and Worldbase-file links are character-text features, not Worldbase-to-Worldbase syntax.

### Insert and resize images

1. Place the cursor in a character text box or the Worldbase editor.
2. Click **Insert image** and choose a file, or paste an image.
3. The app inserts a marker such as `[[image:example-id]]`. Keep the actual ID generated by the app.
4. Optionally add a width before the closing brackets:
   - `[[image:example-id|300px]]` sets a width of 300 pixels.
   - `[[image:example-id|50%]]` sets a width to 50% of the available space.

Images retain their proportions and do not exceed the available content width. To change the size, edit the marker; to remove the image from the text, remove its marker. A missing image is shown as unavailable.

## Saving, backups, and import

### Browser saving

Reremi WD automatically saves workspace changes in browser storage. The character editor's **Save** finishes editing; the family-tree editor's **Save** applies its draft. Worldbase edits and relationship changes are saved automatically. These are not online synchronization controls.

Data belongs to the browser's storage for the site or local page being used. A different browser, browser profile, device, private browsing session, or site address can have a separate workspace. Storage may be cleared by browser settings or operating-system policies.

### Export a backup

1. Open **Settings** using the gear button.
2. Under **Import and export**, click **Export database (.rwd)**.
3. Select the worlds to export and click **Export .rwd**. If there are no worlds, the complete database is exported.
4. Keep the downloaded file somewhere safe.

Selecting all worlds exports the complete workspace, including items without a world. Selecting only some worlds exports a filtered subset; items outside those worlds, including unassigned items, may be omitted. Review the export selection before relying on it as a complete backup.

The `.rwd` file contains your workspace content, including text and embedded images and files. Treat it as private if your material is private.

### Import a backup

1. Open **Settings** and click **Import database (.rwd)**.
2. Select a valid `.rwd` file.
3. Review the item counts and choose:
   - **Add / merge** to add new items and update matching items.
   - **Replace everything** to replace the current browser workspace with the imported data.
   - **Cancel** to leave it unchanged.
4. If replacing, choose whether to download a backup of the current workspace first.

Merge can update existing material; it is not guaranteed to keep both versions of a matching item. Imported appearance and language preferences may also be applied. Export a current backup before either merge or replacement.

### Working across devices or with other people

Export a `.rwd` file and transfer it securely to another device, then import it there. Automatic conflict detection and real-time collaboration are not provided by the current interface. Coordinate edits and keep backups to avoid overwriting someone else's work.

## Settings

Open the gear button in the top bar.

- **Theme:** Choose Light, Dark, or Black.
- **Accent color:** Choose a custom color.
- **Language:** Choose English or Polish for the interface. Your own text remains your own content.
- **Import and export:** Back up or import `.rwd` files.
- **Reset preferences:** Restore the default theme, accent color, and language. This does not reset your workspace.
- **Reset database:** Clear materials from this browser after confirmation. You can download a backup first. Files already saved separately are not deleted.

## Troubleshooting

### My work is missing

Check that you are using the same browser, profile, device, and site address. Check the world selector: an item may be in another world or visible under **All Worlds**. If browser storage was cleared, import a backup.

### A character, tree, or file is not visible

Select **All Worlds** and look again. Worldbase files can be assigned to multiple worlds through their **i** metadata window. Confirm that a character exists before adding it to a relationship or family tree.

### A link or embedded file does not work

Check spelling and capitalization against the destination's name. Duplicate names can make a reference ambiguous. Check the relevant world assignment and update the marker if the target was renamed or deleted.

### An image is not displayed

Check that its image marker is intact and that the image was inserted into that text box or Worldbase file. If you added a size, use a number followed by `px` or `%`, as in `[[image:example-id|300px]]`. Replace `example-id` with the actual image ID.

### Import fails

Choose a supported Reremi WD `.rwd` export rather than a different file type or an incomplete file. Do not edit the backup unless you understand its structure. Keep the original backup and try another copy if the file is damaged.

### The browser reports that storage is unavailable or full

Check browser storage permissions and available space. Images and attached files increase storage use. Export a backup while you can, and avoid clearing site data without a verified backup.
