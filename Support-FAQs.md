#### How to Find the Application Data Directory

The location of your application data varies depending on your operating system.
* For Windows-based operating systems, the path is `%APPDATA%/Apple Music/`
* For Linux users, the AppData can be found in `.config/Cider/`.
* For macOS the path is `Library/Application Support/Cider/`.

***

#### MPRIS Integration Information

For those who are using Linux and intend on using a script to display song information, you can utilise the ACider MPRIS integration with the `org.mpris.MediaPlayer2.Cider` or Cider identifier. If you wish to find out more about MPRIS, visit the [arch wiki page](https://wiki.archlinux.org/title/MPRIS).

***

#### Why is my Discord RPC status not appearing?

Firstly, check to make sure Game Activity is turned on in the Discord settings, in the Activity status category.

<details>
<summary>Snap Store Issues</summary

If you are using Discord from the Snap Store, you are advised to install from a different source (Discords Website or using another package manager).
The Snap Store version of Discord is known to have issues with DiscordRPC.
</details>

<details>
<summary>Permissions</summary>

Ensure that you are running Discord on a level that is below Apple Music Electron. If Discord is being elevated, Apple Music Electron will be unable to connect.
</details>

***