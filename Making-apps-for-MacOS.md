Please visit my similar project here <https://github.com/xros/nanovna-saver/wiki/Making-apps-for-MacOS>. Here I demonstrated how to build apps for nanovna-saver for macOS on different architectures.

And it's basically the same. All you need for extra is that you need to convert the `*.ico` file into `*.icns` for macOS.

You need a Python module called **pillow** by doing this `pip install pillow==11.1.0`

After `pip install -r requirements.txt`, do `python convert_icons.py`.

Then build the app

`pyinstaller --onedir -p src -n QtTinySA QtTinySA.py --window --clean  -y -i tinySA.icns`

You will see an App ready in folder `./dist/QtTinySA.app`. Double-click it to run it.

Then compress the app for saving as **QtTinySA.app-arm64.tar.gz** or **QtTinySA.app-x86_64.tar.gz**

```tar -C dist -zcf ./dist/QtTinySA.app-`uname -m`.tar.gz  QtTinySA.app```

In this way, you can receive macOS apps for ARM64 and x86_64 architectures.