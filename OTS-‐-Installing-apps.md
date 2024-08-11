## App Management Commands Documentation

### `app help`
This command brings up the help menu, providing information about various `app` commands.

#### Example:
```bash
app help
# Displays the help menu with information about app commands
```

### `app install [name]`
This command installs an app from the [Mistium Apps repository](https://github.com/Mistium/apps).

#### Example:
```bash
app install notepad
# Installs the "notepad" app from the Mistium Apps repository

app install "music player"
# Installs the "music player" app from the Mistium Apps repository
```

### `app uninstall [name]`
This command deletes an app from your applications folder.

#### Example:
```bash
app uninstall notepad
# Uninstalls the "notepad" app from your applications folder

app uninstall "music player"
# Uninstalls the "music player" app from your applications folder
```

### `app stats`
This command returns the statistics for all installed store apps.

#### Example:
```bash
app stats
# Displays statistics for all installed store apps
```

### Practical Examples

#### Bringing Up the Help Menu
To display the help menu:

```bash
app help
```

#### Installing an App
To install a specific app, for example, "notepad":

```bash
app install notepad
```

To install an app with a multi-word name, for example, "music player":

```bash
app install "music player"
```

#### Uninstalling an App
To uninstall a specific app, for example, "notepad":

```bash
app uninstall notepad
```

To uninstall an app with a multi-word name, for example, "music player":

```bash
app uninstall "music player"
```

#### Viewing App Statistics
To view statistics for all installed store apps:

```bash
app stats
```

### Advanced Tips

- **Automating Installations**: You can create a script to install multiple apps in sequence. For example, to install "notepad" and "music player":

    ```bash
    app install notepad
    app install "music player"
    ```