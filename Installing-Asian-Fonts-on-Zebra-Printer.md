### Compatibility

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Background

There are many ways of printing Asian fonts on a Zebra printer. One method is to use the Andale font pack, which supports over 51,000 characters, and is capable of supporting multiple languages (such as Traditional/Simplified Chinese, Japanese, Korean, and others). Andale fonts are added to the printer along with encoding files before these characters can be printed.

## Using Zebra Setup Utilities (ZSU) to Install Fonts
To install files on a Zebra printer, the [Zebra Setup Utilities](https://www.zebra.com/us/en/support-downloads/printer-software/printer-setup-utilities.html) may be used to send files and communicate directly to the printer.

> **Note:** Zebra Setup Utilities is Windows only.


### Requirements:
- A supported Windows PC
- A supported Zebra Printer
- Download and install [Zebra Setup Utilities](https://www.zebra.com/us/en/support-downloads/printer-software/printer-setup-utilities.html) software
- Andale Font Pack (or other font pack) -- this includes:
    - Andale .ZPL font file - sent to the printer and stored in flash memory
    - Andale .TTF font file - installed on the PC
    - Encoding file (.ZSE) - sent to the printer and stored in flash memory


### Procedure:
1. Open the Zebra Setup Utilities software.

2. Select the desired printer from the Installed Printer list.

3. Select the Open Printer Tools button.

4. On the Tools window, select the Action Tab.

5. From the list of actions, select Send File. When selected, the Command Description updates and a text box with a browse button (...) displays.

6. Select the browse button (...) to navigate to the location of the Andale font pack. Select the Encoding file (.ZSE) to send and store in the Flash memory.
    * GB.ZSE for Simplified Chinese
    * BIG5.ZSE for Traditional Chinese
    * JIS.ZSE for Japanese
    * UHANGUL.ZSE for Korean

7. Repeat Step 6 but this time send the Andale ZPL font file.
    * Andale_simplified.ZPL for Simplified Chinese
    * Andale_traditional.ZPL for Traditional Chinese
    * Andale_japanese.ZPL for Japanese
    * Andale_korean.ZPL for Korean

8. XXXXXX
9. XXXXXX
10. XXXXXX