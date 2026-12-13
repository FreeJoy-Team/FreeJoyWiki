[Start page](../README.md)

# Profiles and controller settings

![Controller in the top bar and profiles in the sidebar](../images/ui/main.png)

## Back up the current settings first

1. Connect the controller, select it in the top bar and click **Read from device**. This replaces the contents of the editor with the controller’s settings.
2. Under **Configuration files** in the sidebar, click **Save** (Ctrl+S / ⌘S). Save a backup as `original.cfg`.
3. Edit the settings and click **Write to device**. This sends the entire configuration to the selected controller. Test the result in your game.

After a successful read, **Write to device** turns turquoise when the editor differs from the controller. It returns to its normal colour after a successful write or when you undo all changes. Read again after switching devices. Until then, a neutral button tells you nothing about whether the settings match.

## One profile per game

Save the settings under the game’s name. The folder icon selects the directory for the profile list. Choosing a profile or using **Open** (Ctrl+O / ⌘O) immediately replaces the editor contents. Save unfinished edits before switching.

**Reset All** restores defaults in the editor after confirmation. Opening, saving or resetting a profile leaves the controller unchanged. To apply a profile or restore a backup, check the selected device and click **Write to device**.

Use compatible firmware and configurator versions. Keep the original file when migrating between versions. Check the pin assignments before writing another controller’s profile.

[Start page](../README.md)
