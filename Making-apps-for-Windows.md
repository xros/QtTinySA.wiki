Please study my another wiki on this page <https://github.com/xros/nanovna-saver/wiki/Making-apps-for-Windows>

It uses the same methodology.

`pyinstaller --onefile -p src -n QtTinySA QtTinySA.py --window --clean -y -i tinySA.ico --add-data "QtTSAprefs.db;."`

Then go to folder `dist` and run the app **QtTinySA.exe**