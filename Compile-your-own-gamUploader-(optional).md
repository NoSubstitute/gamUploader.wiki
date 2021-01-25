Download/Copy the content of the source dir to local Windows 10 device with Python installed.

Edit the windows-gam.spec file if you put the source dir anywhere but C:\gamUploader-main\source.

```pathex=['C:\\gamUploader-main\\source'],``` has to reflect the actual path to the source for the compile to work

Open a terminal window and run the windows-build.bat file.

After a short while there will be a source/gamUploader dir created, and inside will be a gamUploader.exe binary which you can use instead of the pre-compiled version in this repo.

Do note that the code is only verified to work on recent Windows 10, and will not necessarily work on other versions of Windows.

Also, MS Windows Defender does **_not_** like pyinstaller exe-files, so it will most definitely warn och try to quarantine the file. :-)

I recommend you exclude both the C:\gamUploader dir and the C:\\gamUploader-main before trying to do anything.