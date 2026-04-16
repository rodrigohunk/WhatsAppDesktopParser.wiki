This is a WhatsApp Desktop for Windows Parser! It preferably uses as input the databases deciphered by the tool [ZapixDesk](https://medium.com/@alberto.magno/whatsapp-desktop-and-web-live-forensics-4n6-233f640e9fb3).
Only works with UWP version; WebView2 version, i didn't receive yet!

Command line: python WhatsAppDesktopParser.py -i D:\m123-26\messages.dec.db .

-i parameter: deciphered messages.db

WhatsAppDesktopParser will try to find the file contacts.dec.db in the same folder (can be edited in the source code) to parse the contact names.

Also, it will consider this folder as the main path for the folder containing media files (if extracted using ZapixDesk, usually the folder "shared\transfers" should be placed here, in this very same main folder).

If not found, contact names will not be parsed, or media files will not be shown.

To get full parsing, the folder containing messages.dec.db should also contains contacts.dec.db and the .\shared\transfers folder.
<img width="1024" height="1536" alt="WhatsAppDesktopParserDesfocado" src="https://github.com/user-attachments/assets/c35a6d9c-9c17-4c40-8cc9-8fa465b9a116" />
