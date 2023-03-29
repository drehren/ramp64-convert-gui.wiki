# RaMp64 Convert GUI

A minimal GUI application to convert between libretro's Mupen64-Plus core save files (SRM) and "native" ones (EEPROM, SRAM, FlashRAM, and Controller Packs).


## Usage TL;DR

1. `File` > `Add File` and/or `File` > `Add Directory` to load save files
2. (Optional) Specify Output Folder by clicking the `Select Directory...` button
3. Press the `Validate` button (this is a "minor" validation, the conversion can still fail)
4. Press the `Convert` button to proceed with the conversion

## How-To

![Empty](https://user-images.githubusercontent.com/2888452/228607457-501d04e1-20d7-4254-8dc5-9fdf76dd6d08.png)


### File Menu

![File Menu](https://user-images.githubusercontent.com/2888452/228607920-f658d651-e2e4-4110-a4f8-2cea8fa42607.png)

To add new files to be processed, click either `File` > `Add File` and/or `File` > `Add Directory`.
`Add Directory` will scan files with valid extensions and add them to the list

#### Options

Clicking `Options` will bring up the conversion options window. 

![Options](https://user-images.githubusercontent.com/2888452/228608119-3fba783d-cb6f-45fc-aa05-465bc48b1af4.png)

* Overwrite Existing Files: checking this option will overwrite any existing files.
* Swap Bytes (EEP/FlashRAM): checking this option will make swap the bytes of EPP and FlashRAM saves before writing its contents to a file.
* Output Mupen Pack on split: checking this option will make the application to produce a single *.mpk file for each converted *.SRM file.

#### Close

Clicking `Close` will close the application

### Entries Menu
![Entries Menu](https://user-images.githubusercontent.com/2888452/228609535-7178f64b-b495-4137-90b7-eff91d7cbf53.png)

The `Entries` menu will be enabled when at least one save file was added.

* `Select All`: will select all entries.
* `Remove Selected`: will remove selected entries from the list.
* `Remove All`: will remove all entries from the list.

## Entries List

![Entry Selected](https://user-images.githubusercontent.com/2888452/228610010-578702e5-ed2d-4d36-9e8a-9af44822a5e4.png)

Clicking on an entry in the list will open its options pane, where its mode and the actual save files involved in the conversion can be selected.

### Mode: Create
![Create](https://user-images.githubusercontent.com/2888452/228610396-bb94dffb-6705-4dd8-8800-f8a1732509d5.png)

The `Create` mode is used to produce a new SRM file, from the enabled selections in the list.

Only a single `Battery File` can be used.

When using `Controller Pack` (memory packs), a Mupen Pack or any combination of Player Packs can be used.

A `Create` entry is valid only when at least a `Battery File` or a `Controller Pack` file exist.

### Mode: Split
![Split](https://user-images.githubusercontent.com/2888452/228611312-10b3c455-183b-4f97-8a98-300548471630.png)

The `Split` mode is used to get the "native" saves from an existing uncompressed *.SRM file.

A *.SRM file is required.

## Output Folder
![Output Folder](https://user-images.githubusercontent.com/2888452/228612669-bf636768-5f39-48ce-8232-27059b87e42d.png)

Click this button to select a directory where all generated files will be saved to.

## Validate
![Validate](https://user-images.githubusercontent.com/2888452/228612899-e6c3df30-396d-4411-a61e-65a164efe8dc.png)

Click this button to perform a simple validation of the parameters for each entry. If any has an issue, it will be highlighted and shown.

![Validation Message](https://user-images.githubusercontent.com/2888452/228613330-c3c096e2-7656-446c-8d15-e18bdd1ab210.png)

## Convert
![Convert](https://user-images.githubusercontent.com/2888452/228613431-5ac713d5-ca6b-41dd-a51b-7a885b0aeba2.png)

Click this button to convert all entries in the list.

All entries that are successfully converted will be removed from the list. Other will remain.

If there are conversion errors, a message box will appear.

![Conversion Error](https://user-images.githubusercontent.com/2888452/228614223-b4176720-c125-4471-bb7f-4a67b1e41667.png)

Then, when at least a successful conversion happens, a message box with some details will appear.

![Successful Conversion](https://user-images.githubusercontent.com/2888452/228614406-653b3c02-c1fc-48de-b529-1aed245bf2c8.png)









