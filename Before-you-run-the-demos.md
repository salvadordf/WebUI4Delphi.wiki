All WebUI applications need a library.

Depending on the operating system you use, you'll need to load a different library: 
* Windows applications need to load the _webui-2.dll_ library.
* Linux applications need to load the _webui-2.so_ library.
* MacOS applications need to load the _webui-2.dylib_ library.

Those libraries are available in the [Releases](https://github.com/webui-dev/webui/releases) section of the main [WebUI](https://github.com/webui-dev/webui) repository but they are also available in the _bin64_ directory of this repository.

The bin64 directory also includes the debug libraries in case you need to get more debug information in the console.

In the case of Windows or Linux applications you can place the WebUI library in any directory as long as you set the WebUI.LoaderDLLPath property accordingly.

In the case of MacOS applications the webui-2.dylib [dynamic library](https://developer.apple.com/documentation/xcode/embedding-nonstandard-code-structures-in-a-bundle) must be in the _MyApplication.app/Contents/Frameworks_ directory. See the _demos/FMX/Minimal_ demo for all the details.

Additional notes :
* If you use the debug libraries you may see browser windows that didn't close properly.