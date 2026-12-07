<p align="center">
  <img src="src/images/banner.png" alt="File Bridge AI" width="70%" style="display: block; margin-left: auto; margin-right: auto;">
</p>

File Bridge AI is a Windows desktop application. It connects to a remote Unix-like machine over SSH, shows this computer and the remote computer side by side, and copies files between this computer and the remote computer.

## Requirements

File Bridge AI 1.5.0 is a 64-bit Windows application. The published files are in FileBridgeAi-1.5.

The .NET runtime is included in that folder (Microsoft.NETCore.App 10.0.15 and Microsoft.WindowsDesktop.App 10.0.15). The .NET SDK is not required. A separate .NET install is not required.

The Microsoft Edge WebView2 Evergreen Runtime must already be installed. Windows 11 includes it. The folder contains WebView2Loader.dll only. It does not contain the runtime.

Leave every file in FileBridgeAi-1.5 in place, including the DLLs and Terminal\www.

.NET 10 is supported on 64-bit Windows 10 and Windows 11 as documented by Microsoft.

## Run the application

From the repository root in PowerShell:

```powershell
& ".\FileBridgeAi-1.5\FileBridgeAi.App.exe"
```

From any directory, with a placeholder path:

```powershell
& "C:\path\to\File_Bridge_AI\FileBridgeAi-1.5\FileBridgeAi.App.exe"
```

In File Explorer, open FileBridgeAi-1.5 and double-click FileBridgeAi.App.exe.

The working directory does not have to be FileBridgeAi-1.5. The executable must stay in that folder with its DLLs and Terminal\www.

## What you see at startup

The application opens the connection window first. Its title is File Bridge AI. It lists remembered computers and has Connect New Device, Edit, Delete, and Connect. Double-clicking a computer in the list connects to it.

Connect New Device saves an optional name, a host, a port (the box starts at 22), a username, an authentication method, and an optional initial remote directory. The connection list shows the name when one was saved. Otherwise it shows user@host:port. The methods are Private key file, Password, and Keyboard-interactive. For a private key, the user chooses the key file. The password and the key passphrase are not saved.

Edit opens those same fields for the selected computer. The window title is Edit connection. Save replaces that computer in the list.

Connect uses the selected computer. Password and private-key logins ask for the secret at that time. The label is Password or Passphrase. Keyboard-interactive asks during login. The window title is Sign in. Before the session is used, the host key is shown with the host, port, key type, and SHA-256 fingerprint. An unknown host does not continue until the user chooses Yes. A changed key does not open the main window. Replace stores the new key and says this connection will still be refused. The status line then says to connect again.

Remembered computers are stored in `%AppData%\FileBridgeAi\hosts.json`. Delete removes the selected computer from that list. The accepted host key is left in place. Accepted host keys are stored in `%AppData%\FileBridgeAi\known_hosts`. Passwords, passphrases, and API keys are not stored in the repository.

Closing the connection window exits the application when the main window is not open. Disconnect returns to the connection window.

## The connected window

After login, the window title is the host, a colon, the port, and Connected. The window has two file panes and an assistant column, with a bash pane under the file panes. A divider above the terminal can be dragged. The toolbar shows Connected, Configuration, a theme button, and Disconnect. The theme button switches between light and dark. The application starts in the Windows app theme. The button label is Light or Dark for the theme in use. That choice is not saved. While a copy is running, Cancel is shown.

Host files lists this computer, starting at the user profile.

Target files lists the remote computer over SFTP. A saved initial directory is opened when it can be listed. If it cannot, the remote home directory is opened and the pane says the initial directory could not be opened.

The panes change directory independently. Each has a path box, Parent, and New file. Enter in the path box opens that path. Each list has Name, Kind, Size, and Modified. Kind is Directory, File, or Link. Several rows can be selected in one pane. Selecting a row in the other pane clears that selection, so only one pane is highlighted at a time. Double-clicking a directory opens it. Double-clicking a link does not open it.

Between the panes, Transfer Selection copies the highlighted files to the other computer. A selection on this computer goes to the folder open on the target. A selection on the target comes back to the folder open on this computer. Directories and links are not copied. When the destination already has a file of that name, Replace file shows the file name, the local size, the local modified time in UTC, the remote size, and the remote modified time in UTC. Yes replaces that file. No skips it. Yes to All replaces the remaining files in that copy. Cancel stops the copy. During a copy, the status line shows the file name and how many bytes have been copied.

Double-clicking a file on the remote computer opens it in its own text window. Double-clicking a file on this computer does the same, unless an IDE has been chosen under Configuration. In that case the chosen IDE opens the file. New file still opens the built-in text window on either side. Closing an unsaved built-in editor asks to save, discard, or cancel. Text is UTF-8. A file that is not valid UTF-8 is not overwritten.

The bottom pane is a bash terminal on the target. Its header is the folder open in Target files. It asks for the password or key passphrase again for that login. That window is titled Shell login. Keyboard-interactive asks again during that login. When the command line is empty, opening a target folder moves the shell there. If the user has already typed, that move waits. Sync Terminal, under Transfer Selection, sends it. Jump to location does the same move for a target directory chosen from the right-click menu. If that jump waits because the command line is not empty, the status line says so. If bash is missing, the pane stops and does not try another shell. It says that bash is not available on the target.

The assistant column has a question box, Ask, and a read-only result. Enter asks the question. Shift+Enter starts a new line. It can list a folder, read a `.txt` file, or search `.txt` files under the directory open in either pane. It does not create, update, delete, move, or execute files.

## Configuration

Configuration on the main-window toolbar opens a menu with System and AI Model.

System stores the IDE used to edit a file on this computer. Browse selects the IDE's `.exe`. OK saves that path. Cancel leaves the saved path unchanged. An empty path is allowed, and then a double-click uses the built-in editor. The path is stored in `%AppData%\FileBridgeAi\ide.json`. It is not stored in the repository.

AI Model sets the model address, the model name, and the API key file.

When no model has been saved, the address, the model name, and the API key file start empty. When OK is used and both the address and the model name are filled in, that model is saved in `%AppData%\FileBridgeAi\models.json`, in the same folder as the saved computers, and it is the model used the next time the application starts. The window lists those saved models, and choosing one fills the address, the model name, and the key file. Delete removes the selected saved model from that list. The file stores the key path only, not the key. The API key is a file the user chooses. The application reads that file when the user presses Ask and sends it only as a bearer token. The key is not part of this repository. The button is Choose API key. The chooser lists .key files, and it also lists all files.

The license is the MIT text in LICENSE.
