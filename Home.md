Contents:

- [Using LEP-downloader](#)
  - [Way A: As Python script (with Python)](#as-script)
  - [Way B: As Executable file (without Python)](#as-exe)
  - [Options. A quick explanation of how they work](#Options)
- [Executable files for different platforms](#)


# Using LEP-downloader

### <a id="as-script"></a> a. As Python script (with Python)

Installing Python is no different than installing other apps for your OS. Go to downloads page on [python.org](https://www.python.org/downloads/). Download the latest version for your OS or any version older than 3.5. Then run Python installer and follow its steps.

>*Please let me know if you need additional guide (with screenshots) for installing Python for certain OS. I'll try to write such guide or help you individually.*

When Python is installed you can execute script in command line (see Usage in readme file)


### <a id="as-exe"></a>b. As Executable file (without Python)

You can download one executable file for your OS. In this case you don't need to install Python.  
I pre-bundled such files via [PyInstaller](https://www.pyinstaller.org/) for most popular platforms among desktop OS.

| OS | File Name | Ver. 2.0.5 |
|-----------|:-----------:|-----------:|  
| Windows x64 (64 bit) | LEP-downloader.exe | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/windows-64bit/LEP-downloader.exe) |  
| macOS (64 bit) | LEP-downloader | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/macos-64bit/LEP-downloader) |  
| Ubuntu (64 bit) | LEP-downloader | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/ubuntu-64bit/LEP-downloader) |  
| Windows x86 (32 bit) | LEP-downloader.exe | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/windows-32bit/LEP-downloader.exe) |

After downloading, you can run this file by double clicking on it. This is equivalent to executing it in command line without arguments (i.e. all audio files).
>Pay attention: Your OS may find this file unsafe during the first run of it. For example on Windows 10 the window of Windows Defender SmartScreen warns you about this. If you trust a developer, click 'More info' link and then click 'Run anyway' button.  
On other platforms, OS may request permission to change the folder, or also to first run the file. Do it carefully.

To execute file in command line,  
for macOS and Ubuntu users: open Terminal, navigate to the folder, for example `cd ~/Downloads`, where executable file is located,  and run it `./LEP-downloader`

for Windows users: open command line (cmd) and the same steps (commands) will look something like this:

    cd %USERPROFILE%/Downloads
    LEP-downloader

I think few people will run the program (script) to download all the audio files. Therefore, several options (arguments) have been added with which you can download only certain episodes. Let's look at them.

## Options