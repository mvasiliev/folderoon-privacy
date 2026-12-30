# Privacy policy of Folderoon

Last updated: 2026-12-30

Folderoon is a file manager. It does not send any information to its developer or to advertisers, and it has no accounts,
analytics or telemetry of its own.

## What it uses

- **Files and folders** that you browse are read on your computer, to show them and to do what you ask, such as copying.
- **Servers and network computers**: when you connect to one, it receives your login (from Folderoon for servers, from Windows for network computers) and the files you transfer.
  These connections go directly from your computer to the one you chose. Opening the network list searches the local
  network for computers.

## What it saves on your computer

- Your settings: theme, the last open folders, servers (address, user name and the location of your
  private key file, not the key itself), network computers you opened by name, and the fingerprints of server keys you trust. They are in `%LOCALAPPDATA%\Folderoon\settings.json`.
- Passwords, only if you tick **Remember password**. They are kept in Windows Credential Manager.
- For network computers, Windows itself asks for the login and can remember it. Folderoon does not see or save it.

Uninstalling the Microsoft Store version normally removes your settings, but not saved passwords. Uninstalling any other
version leaves both in place. To remove everything yourself, choose **Forget** for each server in the SSH menu, then delete
the folder `%LOCALAPPDATA%\Folderoon`.

## Microsoft

If you install Folderoon from the Microsoft Store, Microsoft may collect information about installs and crashes and share
reports with the developer. The Microsoft privacy statement covers that.

## Contact

Use the support contact on the Microsoft Store page of Folderoon.
