### Change monitoring :
- Internet Setting call : "inetcpl.cpl ,4"
- Internet Setting registry key :
  
  "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Internet Settings\"
  - "ProxyServer"
  - "ProxyEnable"

### Build instructions
- [Inno Setup](https://jrsoftware.org/isdl.php) is used as installer, install it in user mode (or edit post-build script).
- If you do not want to build installer in release, remove post build script.
  
  Post-build script doesnt apply to debug.