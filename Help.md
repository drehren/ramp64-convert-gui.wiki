# Menu

![imagen](https://user-images.githubusercontent.com/2888452/228953705-417e0558-e71a-4851-bebf-c235027fafda.png)

## File

![File](https://user-images.githubusercontent.com/2888452/228953604-59355352-6de8-4743-9b65-8b01404184c8.png)

To add new files to be processed, click either `File` > `Add File` and/or `File` > `Add Directory`.
`Add Directory` will scan files with valid extensions and add them to the list.

### File > Options

Clicking `Options` will bring up the conversion options window. 

![Options Window](https://user-images.githubusercontent.com/2888452/228953831-5a1fb8b0-bf31-4497-a283-bc7897933c30.png)

* Overwrite Existing Files: checking this option will overwrite any existing files.
* Swap Bytes (EEP/FlashRAM): checking this option will make swap the bytes of EPP and FlashRAM saves before writing its contents to a file.
* Output Mupen Pack on split: checking this option will make the application to produce a single *.mpk file for each converted *.SRM file.

### File > Close

Clicking `Close` will close the application.

## Entries
![Entries](https://user-images.githubusercontent.com/2888452/228967705-ebc68eec-c427-4642-b47c-9d9ca6f01994.png)

The `Entries` menu will be enabled when at least one save file was added.

* `Select All`: will select all entries.
* `Remove Selected`: will remove selected entries from the list.
* `Remove All`: will remove all entries from the list.
* `Show Invalid`: will show all currently invalid entries from the list.

# App

## Entries List

![Entry](https://user-images.githubusercontent.com/2888452/228968062-d1bb9b25-6c46-4843-b067-25edcc12af50.png)

Clicking on an entry in the list will open its options pane, where its mode and the actual save files involved in the conversion can be selected.

### Mode: Create
![Create](https://user-images.githubusercontent.com/2888452/228968340-f97275d4-32ac-4e7a-8bfe-270ea72532db.png)

The `Create` mode is used to produce a new SRM file, from the enabled selections in the list.

Only a single `Battery File` can be used.

When using `Controller Pack` (memory packs), a Mupen Pack or any combination of Player Packs can be used.

A `Create` entry is valid only when at least a `Battery File` or a `Controller Pack` file exist.

### Mode: Split
![Split](https://user-images.githubusercontent.com/2888452/228968469-eafee652-c8e4-4f09-8ada-7e58057445c6.png)

The `Split` mode is used to get the "native" saves from an existing uncompressed *.SRM file.

A *.SRM file is required.

## Output Directory
![Output Directory](https://user-images.githubusercontent.com/2888452/228968546-bcfa1567-e919-40fb-9f2c-27bfbc25c421.png)

Click this button to select a directory where all generated files will be saved to.

## Convert
![Convert](https://user-images.githubusercontent.com/2888452/228968710-26bed1ec-478b-4d5c-8c02-91da8d9d2120.png)

Click this button to convert all entries in the list.

All entries that are successfully converted will be removed from the list. Other will remain.

If there are conversion errors, a message box will appear.

![Could Not Complete Conversion](https://user-images.githubusercontent.com/2888452/228969026-2f0d4478-516d-4939-bf5a-0b5a0600a724.png)

Then, when at least a successful conversion happens, a message box with some details will appear.

![Successful Conversion](https://user-images.githubusercontent.com/2888452/228969113-999434ee-64f3-4732-9f94-7d6f008ebc97.png)









