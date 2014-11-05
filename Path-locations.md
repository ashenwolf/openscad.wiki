OpenSCAD looks for and saves resources to various paths. This is an overview.

# Env variables

* HOME
* XDG_CONFIG_HOME
* OPENSCAD_FONT_PATH

# Per platform roots

* RESOURCESPATH
* DocumentsPath
   * Posix: $HOME/.local/share
   * Mac OS X: [NSDocumentDirectory], typically $HOME/Documents
   * Windows XP: [CSIDL_PERSONAL], typically C:\documents and settings\username\my documents
   * Windows Vista->: [CSIDL_PERSONAL], typically C:\users\username\documents
* UserConfigPath
   * Posix: $XDG_CONFIG_HOME/OpenSCAD or $HOME/.config/OpenSCAD
   * Mac: 
   * Windows: [CSIDL_LOCAL_APPDATA], typically C:\Documents and Settings\username\Local Settings\Application Data

# Read-only Resources

* libraries: $RESOURCESPATH/libraries
* fonts: $RESOURCESPATH/fonts
* render color schemes: $RESOURCESPATH/color-schemes/render
* editor color schemes: $RESOURCESPATH/color-schemes/editor

# User Resources

* libraries: $DOCUMENTSPATH/libraries
* fonts
   * $HOME/.fonts
* render color schemes: $USERCONFIGPATH/color-schemes/render
* editor color schemes: $USERCONFIGPATH/color-schemes/editor

# Misc Resources

* GUI preferences
* backups: $DOCUMENTPATHS/backups