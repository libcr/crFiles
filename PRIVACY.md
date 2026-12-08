# crFiles Privacy Policy

Last updated December 8, 2026

This policy covers the crFiles desktop app for Linux, Windows, and macOS. You can browse, preview, organize, and search local files without a crFiles account. crFiles processes those files and search queries on your device. When you use a network feature, the information other devices receive depends on which feature you enable.

## Files and searches

crFiles reads the folders it displays and uses file names, paths, sizes, dates, and permissions to show their contents. It reads file content to generate previews, work with archives, and find matches in the folder you search. A content search can read document text and embedded photo metadata, including camera details and GPS coordinates stored in an image. Search results can show matching excerpts. crFiles does not build a permanent index of file contents.

In the Mac App Store version, macOS asks you to choose a folder when crFiles needs access. The app saves that grant on your Mac so you can reopen the folder after a restart.

If you open a file in another application, that application gains access to the file. If you copy a path or file reference, crFiles places it on the system clipboard, where other applications with clipboard access can read it.

## Information kept on your device

| Information | Purpose and controls |
| --- | --- |
| Workspace and preferences | crFiles saves folder paths, bookmarks, tab layouts, and view settings so you can resume your work. You can remove bookmarks and change your saved layout in the app. |
| Previews | crFiles caches thumbnails so it can display them again. The on-disk cache can contain small images of file contents after you leave a folder. It has a size limit and discards older entries as space is needed. |
| Activity history | A local database can record when you visit a folder, open a file, change files, or send or receive a transfer. Entries can include source and destination paths, the time, and the outcome. In **Settings → History**, you can turn recording off for individual event types and choose a retention period of 7, 30, 90, or 365 days. The default is 30 days. Turning off an event type stops new entries. Existing entries expire under the retention setting. |
| Trash | crFiles keeps items moved to its own Trash along with their original paths so you can restore them. To permanently remove those copies, open **crFiles Trash → Empty Trash** and confirm. |

## Nearby devices and file transfers

**Android Quick Share** is on by default and starts receiving requests when crFiles opens. Compatible devices can discover your device name. Quick Share can use Bluetooth to discover or wake nearby devices and a local network connection to transfer files. On macOS, it can request Bluetooth permission for discovery and location permission to identify the Wi-Fi network when connecting through a hotspot. Local diagnostic logs can include Bluetooth addresses and device identifiers.

For an incoming Quick Share transfer, compare the pairing code and accept the request before files are saved. You can change the advertised name and receive folder, or turn the service off, in **Settings → Quick Share**.

**Desktop nearby sharing** is off by default. When you enable it, crFiles uses local network discovery. Nearby peers can see your sharing name and avatar. If you advertise a folder, peers can see its target name and offer files for delivery there. The share stays active after you close its tab. To withdraw it, turn off the folder’s **Share** toggle or remove it under **Sharing folders**.

Desktop transfers use pairing codes and TLS encryption. The receiving device gets the files you send, including their names, contents, and any embedded metadata. crFiles saves pairing information for devices you trust. You can remove a peer in **Trusted devices** and choose in **Settings → Nearby sharing** whether trusted peers’ transfers are accepted automatically.

Received files stay in the receiving folder until someone moves or deletes them. Changing a sharing setting does not remove copies already delivered. On Windows and macOS, closing the window can leave sharing active in the system tray. Choose **Quit** to stop crFiles.

## Sync and network servers

In versions with **Sync to**, both devices must approve a continuing relationship for a selected file or folder. While crFiles runs, later changes can transfer automatically in the permitted direction. Two-way sync allows changes from either device. You can pause or remove the relationship under **Syncing**. Removing it leaves existing files and local recovery copies on the devices.

In versions with **SMB network browsing**, you can enable it under **Settings → Experimental** and restart crFiles. It is off by default. When you connect to a file server, crFiles uses the credentials you submit, or guest access, to authenticate. The server receives the file requests and any data you upload. crFiles keeps credentials in memory and can save server or share addresses in your workspace. Opening a remote file can create a temporary local copy. If you choose a server folder as a receive target, incoming files are staged on your device and then uploaded to that server. An interrupted transfer can leave a local copy in the receive cache.

## Contact

For questions about this policy or how crFiles handles your information, email the developer at [wrxzzj@gmail.com](mailto:wrxzzj@gmail.com).
