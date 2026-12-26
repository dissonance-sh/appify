# appify

a lightweight open source bash script that adds windows .exe files to your Linux app menu.
it creates a .desktop entry that launches the program through Wine, and extracts the program's own icon so it looks native in your menu.
has pretty niche use cases, but can be a time saving tool.
## Requirements

- wine
- icoutils (for icon extraction)

## Install

1. install dependencies for ur distro (CachyOs install because its what I use)
```bash
sudo pacman -S wine
sudo pacman -S icoutils
```
2. install appify
```bash
git clone https://github.com/dissonance-sh/appify
cd appify
mkdir -p ~/.local/bin
cp appify ~/.local/bin/
chmod +x ~/.local/bin/appify
```

## Usage
```bash
appify /path/to/program.exe
```
OR
```bash
cd /path/to/
appify program.exe
```

Then find the program in your app menu like any other application.

## How it works

- 	checks if file exists and its name ends in .exe
-	extracts the icon with wrestool
- 	writes a .desktop entry to ~/.local/share/applications/
- 	sets the working directory to the program's folder
- 	works for apps that need their files nearby
-	handles spaces in file names

## Roadmap

- 	convert icons to PNG for programs that don't support .ico
- 	categories and terminal settings
-	"unappify", single and bulk delete for .desktop files

## Limitations

- 	only checks that file name ends in .exe
-	early version; expect rough edges. issues and suggestions welcome.
- 	moving or renaming the .exe breaks the menu entry
-	only tested on CachyOS
