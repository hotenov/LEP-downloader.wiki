Contents:

- [Using LEP-downloader](#)
  - [Way A: As Python script (with Python)](#as-script)
  - [Way B: As Executable file (without Python)](#as-exe)
  - [Options. A quick explanation of how they work](#Options)
    - [--help](#--help)
    - [--episode](#--episode)
    - [--onlyvideo](#--onlyvideo)
    - [--folder](#--folder)
    - [--startdate](#--startdate)
    - [--enddate](#--enddate)
    - [--last](#--last)
    - [--withoutanymedia](#--withoutanymedia)
    - [--verbose](#--verbose)
    - [--quiet](#--quiet)
    - [--version](#--version)
    - [--savejson](#--savejson)
    - [--withaddons](#--withaddons)

# Using LEP-downloader

### <a id="as-script"></a> a. As Python script (with Python)

Installing Python is no different than installing other apps for your OS. Go to downloads page on [python.org](https://www.python.org/downloads/). Download the latest version for your OS or any version older than 3.5. Then run Python installer and follow its steps.

>*Please let me know if you need additional guide (with screenshots) for installing Python for certain OS. I'll try to write such guide or help you individually.*

When Python is installed you can execute script in command line (see [Usage](https://github.com/hotenov/LEP-downloader#description) in the Readme file)


### <a id="as-exe"></a>b. As Executable file (without Python)

You can download one executable file for your OS. In this case you don't need to install Python.  
I pre-bundled such files via [PyInstaller](https://www.pyinstaller.org/) for most popular platforms among desktop OS.

| OS | File Name | Ver. 2.0.5 |
|-----------|:-----------:|-----------:|  
| Windows x64 (64 bit) | LEP-downloader.exe | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/windows-64bit/LEP-downloader.exe) |  
| macOS (64 bit) | LEP-downloader | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/macos-64bit/LEP-downloader) |  
| Ubuntu (64 bit) | LEP-downloader | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/ubuntu-64bit/LEP-downloader) |  
| Windows x86 (32 bit) | LEP-downloader.exe | [Download](https://github.com/hotenov/LEP-downloader/raw/master/dist/2.0.5/windows-32bit/LEP-downloader.exe) |

After downloading:  
1. (on macOS and Ubuntu) Set permission for this file with command: `chmod a+rx ~/Downloads/LEP-downloader`  
2. (you can) Run this file by double clicking on it (on Windows and on macOS). This is equivalent to executing it in command line (Terminal) without arguments (i.e. all audio files). *On Ubuntu such an easy way does not work, see below how to run it in Terminal*
>Pay attention: Your OS may find this file unsafe during the first run of it. For example on Windows 10 the window of Windows Defender SmartScreen warns you about this. If you trust a developer, click 'More info' link and then click 'Run anyway' button.  
On other platforms, OS may request permission to change the folder, or also to first run the file. Do it carefully.

To execute file in command line (Terminal):  
for macOS and Ubuntu users: open Terminal, navigate to the folder, for example `cd ~/Downloads`, where executable file is located,  and run it `./LEP-downloader`

for Windows users: open command line (cmd) and the same steps (commands) will look something like this:

    cd %USERPROFILE%/Downloads
    LEP-downloader

> Do not know how to open the terminal? [This page](https://github.com/hotenov/LEP-downloader/wiki/How-to-open-Terminal-(or-Command-Prompt)) should help you.

I think few people will run the program (script) to download all the audio files. Therefore, several options (arguments) have been added with which you can download only certain episodes. Let's look at them.

## Options

I will give examples with executable file `LEP-downloader.exe` without extension on Windows. *Choose the way as you prefer: specify the extension or not. Both of them are appropriate.*  
On macOS and on Ubuntu don't forget to type `./` before the file name, i.e. `./LEP-downloader`  
If you execute as python script do not forget to specify the file extension and interpreter (when it's needed): `python3 LEP-downloader.py`  
All of the following arguments (options) will work for python script as well.

### --help

Short version is: `-h`  
For what: To display help message with all options and exit (stop execution)

    LEP-downloader -h

### --episode

Short version is: `-ep`  
For what: To specify episode number (or range of episodes) for downloading

To download one numbered episode, examples:

    LEP-downloader -ep 128
    LEP-downloader --episode 3

To download range of numbered episodes, example:

    LEP-downloader -ep 99-101

will download three episodes: 99, 100, 101

To download ALL episodes, execute:

    LEP-downloader -ep 0-xxx
or

    LEP-downloader

Both commands do the same.

Unnumbered episodes have number 0 inside the script. If you want to download all such episodes execute command:

    LEP-downloader -ep 0

To download from one episode to the last episode, execute:

    LEP-downloader -ep 79-xxx

**Note:** Unnumbered episodes will NOT be downloaded in this case.

### --withpdf

Short version is: `-pdf`  
For what: To download PDF files of exported webpages together with audio or video files. In case you don't want to open the episode's web page every time to find transcript or vocabulary.

> Up to 280 episodes I exported each page manually. That's why these PDF files contains even "Discuss" comments. Then I got tired of doing it manually and with the [WeasyPrint](https://weasyprint.org/) tool I got all the other PDF files automatically. They are already without "Discuss" comments (only main text).

To download all episodes (audio files) and its PDF:

    LEP-downloader -pdf

You can combine this argument with others:

    LEP-downloader -ep 333 -pdf
    LEP-downloader --withpdf -ep 300-332

### --onlyvideo

Short version is: `-vi`  
For what: To download only video files from video episodes. If you prefer to watch videos rather than just listen to their audio tracks.

To download all video episodes:

    LEP-downloader -vi

To download video files (if they exists) for certain range of episodes:

    LEP-downloader -ep 0-200 -vi

To download all video episodes with its pdf:

    LEP-downloader -vi -pdf

### --folder

Short version is: `-to`  
For what: To specify a path to custom download folder. If you do not want to download to the same folder where the executable file (or .py script) is located use this option. 

To download files to the certain folder **on Windows**:

    LEP-downloader -to D:\path\to\folder

or if path contains whitespace(s) wrap it in quotes `" "`:

    LEP-downloader -to "D:\path\to\folder with whitespace"


for **macOS** ans **Ubuntu** users:

    ./LEP-downloader -to /path/to/folder

Specified folder and all intermediate folders will be created if they do not already exist.  
Assume our current directory is Downloads and executable file is here. No sub folders. If we execute this command:

    ./LEP-downloader --onlyvideo -to "LEP/video"

then all video files will be located in "video" folder (inside "LEP" inside "Downloads"). This way of specifying a relative path (with forward slash `/`) also works fine on Windows.

**Note:** If you have not permission to create specified folder then execution will stop.

### --startdate

Short version is: `-d1`  
For what: To specify a start date for date range filtering. Format "YYYY-MM-DD".

If you want to download episodes starting from a certain day to present day use this option. For example, to download all episodes since July 7 2017:

    LEP-downloader -d1 2017-07-07

### --enddate

Short version is: `-d2`  
For what: To specify an end date for date range filtering. Format "YYYY-MM-DD".

Opposite to `-d1`, let you to download all episodes starting from the beginning to specified day.

    LEP-downloader -d2 2018-12-31

Most often both of these options are used in conjunction.

    LEP-downloader -d1 2010-01-01 -d2 2010-12-31

will download all episodes for 2010.

**Note:** Unnumbered episodes are also downloaded when we use filtering by date

> **Known issue:** There is the minor bug ([Issue #3](https://github.com/hotenov/LEP-downloader/issues/3)) with info message when we use date arguments.

### --last

For what: To download only the last episode. Even if you specify the `-ep` or `-d1` , `-d2` options - they will be ignored.

    LEP-downloader --last

### --withoutanymedia

Short version is: `-text`  
For what: To display names list of the posts which have no any media files (only TEXT) for selected episode(s). Several episodes initially contain only text, in other - media files are no longer available.  
When used along with `--withpdf` script downloads pdf files for these posts.

    LEP-downloader -text

To download PDF files for these episodes:

    LEP-downloader -text -pdf

### --verbose

Short version is: `-v`  
For what: To activate verbose mode for displaying more information during execution. 

    LEP-downloader -v

### --quiet

Short version is: `-q`  
For what: To activate quiet mode. There is no question whether to download files or not. Immediately download them. This question has been added in case of an incidental execution.

    LEP-downloader -q


### --version

Short version is: `-V`  
For what: To print script version and stop execution (exit). Note that this is a capital letter `-V`, do not confuse with short version of `--verbose`

    LEP-downloader -V

This option overrides all others (as `--help`), i.e. whatever arguments you specify, the program will still display only the version.

### --savejson

Short version is: `-sj`  
For what: To save database to file "lep-db.json" in the same folder where the media files are downloaded.

If you want to download only result json file, you should specify any numbered episode. The JSON will load before the question of downloading files, for example.

    LEP-downloader -ep 128 -sj

### --withaddons

For what: To download all additional files, which given by Luke on the webpage (and if they added by script author) for selected episode(s).

> There are not many such files now, but I will try to add more in the future. You can check this option for episode #83 (How to Swear in British English) and come back later.

    LEP-downloader -ep 83 --withaddons
