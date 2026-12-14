# fastfetchconfigs
 Personal Fastfetch config files for people to use
# How to use
 (Note that these config files are optimized for Arch Linux)
 Add the files config.jsonc, full.jsonc, min.jsonc, and an optional image named logo.png to your ~/.config/fastfetch/ (Linux or MacOS) or %USERPROFILE%\.config\fastfetch\config.jsonc (Windows) directory. For the regular config file, just running `fastfetch` in your terminal will work. If you want to run Fastfetch with the full or minimal config files, run `fastfetch -c full` or `fastfetch -c min` respectively.
## Physical Memory locator name
 config.jsonc and full.jsonc both display the locator names for your physical memory by assuming the format "BANK #/Controller#-ChannelX-DIMM#" (where # indicates a number and X indicates a letter). This format might not be the format that your Fastfetch reads (if Fastfetch does read your locators like this, you can ignore this. To fix this, you can either edit the code for the file manually (you can view the naming scheme by running `sudo fastfetch -s physicalmemory --format json` and looking for "locator": "locatorname") or by just deleting the physicalmemory modules.
