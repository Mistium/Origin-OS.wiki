## Font Management Commands Documentation

### `font viewall`
This command grabs a list of all installable fonts.

#### Example:
```bash
font viewall
# Displays a list of all installable fonts
```

#### Screenshot:
![Screenshot 2024-02-13 at 14 02 42](https://github.com/Mistium/Origin-OS/assets/92952823/df0492c3-a9e5-485b-a0f3-9a389dd4612d)

### `font install [name]`
This command installs a specific font to your device. Replace `[name]` with the name of the font you want to install.

#### Example:
```bash
font install Arial
# Installs the "Arial" font on your device
```

#### Screenshot:
![Screenshot 2024-02-13 at 14 03 28](https://github.com/Mistium/Origin-OS/assets/92952823/10dfb820-9350-4ab1-9770-28db0d64e77a)

### `font cleardata`
This command clears your loaded character set.

#### Example:
```bash
font cleardata
# Clears the loaded character set
```

### `font use [name]`
This command applies a specific font to your loaded character set. Replace `[name]` with the name of the font you want to use.

#### Example:
```bash
font use Cursed
# Applies the "Cursed" font to the loaded character set
```

#### Terminal Output:
```plaintext
Loaded Font Successfully
```

#### Screenshot:
![Screenshot 2024-02-13 at 14 05 01](https://github.com/Mistium/Origin-OS/assets/92952823/eef9fbb4-a941-475e-bf53-80ee2b7664ac)

### `font viewinstalled`
This command returns a list of all the fonts you have installed.

#### Example:
```bash
font viewinstalled
# Displays a list of all installed fonts
```

#### Screenshot:
![Screenshot 2024-02-13 at 14 06 23](https://github.com/Mistium/Origin-OS/assets/92952823/747f8141-4d92-4002-9e8f-0d1641048965)

### Practical Examples

#### Viewing All Installable Fonts
To see a list of all fonts you can install:

```bash
font viewall
# Displays a list of all installable fonts
```

#### Installing a Font
To install a specific font, such as "Roboto":

```bash
font install Roboto
# Installs the "Roboto" font on your device
# Jk roberto doesn't exist
```

#### Clearing the Loaded Character Set
To clear the currently loaded character set:

```bash
font cleardata
# Clears the loaded character set
```

#### Applying a Font
To apply a font, such as "Cursed", to the loaded character set:

```bash
font use Cursed
# Applies the "Cursed" font to the loaded character set
```

#### Viewing Installed Fonts
To see a list of all fonts you have installed:

```bash
font viewinstalled
# Displays a list of all installed fonts
```