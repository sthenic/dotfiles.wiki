# Windows Subsystem for Linux (WSL)

1. Run

    ```
    Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
    ```

   in an elevated PowerShell. A reboot may be required.

2. Install Ubuntu 18.04 from the Windows app store.

3. Run the Ubuntu app or the target dist, e.g. ``ubuntu1804`` on the command line to set up the user account.

4. Install an X server on the host Windows system, e.g. [VcXsrv](https://sourceforge.net/projects/vcxsrv/).

    * Optionally set the firewall to only allow connections from localhost.
    * Start the X server, make sure to specify 'Multiple windows', 'Clipboard' etc.

5. Install a terminal emulator on the WSL.
    ```
    sudo apt install xfce4-terminal
    ```

    Potentially entire ``xfce`` desktop is needed (though probably not):
    ```
    sudo apt install xfce4
    ```

6. Customization: Arc GTK theme, fonts

    ```
    sudo apt install arc-theme
    sudo apt install fonts-roboto
    sudo apt install fonts-noto
    ```

    ### xfce4

    * General - Scrollbar is: Disabled
    * Appearance - Font Noto Mono Regular
    * Appearance - Uncheck 'Display borders around new windows'
    * Appearance - Set some sane geometry


7. Create a shortcut with the following target

   ```
   powershell -windowstyle hidden -Command "iex \"bash ~ -c 'export DISPLAY=:0.0; export TERM=xterm-256color; export GTK_THEME=Arc:dark; exec xfce4-terminal'\" "
   ```


6. Install [``fzf``](https://github.com/junegunn/):

    ```
    git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
    ~/.fzf/install
    ```


# Resources

* https://token2shell.com/howto/x410/setting-up-wsl-for-linux-gui-apps/

 * https://token2shell.com/howto/x410/opening-linux-terminal-directly-from-file-explorer/

 * https://github.com/QMonkey/wsl-tutorial

 * https://www.reddit.com/r/Windows10/comments/4rsmzp/bash_on_windows_getting_dbus_and_x_server_working/


