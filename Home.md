Welcome to the gamUploader wiki!

# Instructions on how to prepare & package gamUploader.

## The Google Workspace superadmin needs to prepare the gamUploader package before distributing to users.

You must already have a working [GAMADV-XTD3](https://github.com/taers232c/GAMADV-XTD3/wiki) setup, with at least version 5.25.xx.
It doesn't matter if you run your admin GAMADV-XTD3 in Windows, Linux, Mac or Cloud Shell, but the compiled/gamUploader.exe is built for 64-bit Windows 10, so your users need to be on a recent Windows 10, unless another version of gamUploader is released, compatible with other OSs.

### A. Preparing a limited oauth2service.json.

1. Create a new dir in $HOME/.gam/ (%USERPROFILE%\.gam\ in Windows, or wherever you have your .gam dir) for your limited service account.

    Call it "limited". For example /Users/YourName/.gam/limited. One of these example commands should work.

    ```mkdir $HOME/.gam/limited```

    OR

    ```mkdir %USERPROFILE%\.gam\limited```
2. Open .gam/gam.cfg (not the one here in the gamUploader dir!) and create a new section [limited] in your .gam/gam.cfg with references to your main account, but pointing to the limited dir. Save.

    ```[limited]
    customer_id = YourCustomerId
    domain = YourDomain
    config_dir = limited 
3. Then put COPIES of your current gam files in the limited dir. They are needed there initially so you can use gam to create the lesser access.
    ```
    client_secrets.json
    oauth2.txt
4. Select and save the new section. This is important! So you don't accidentally overwrite your main files. (I always recommend having a backup of your main files.)
    
    ```gam select limited save```
5. Create a separate service account to run the gamUploader function. This will create a new oauth2service.json file in the limited dir. Make the name obvious, so you know what it is for. Follow the instructions on screen.

    ```gam add svcacct admin YourAdmin@EmailAddress saname "xyz-limited" sadisplayname "XYZ Limited"```
6. Update the service accounts's access. Follow the instructions on screen. Authorise the account in your browser.

    ```gam user SomeUserIn@Your.Domain update serviceaccount scope https://www.googleapis.com/auth/drive```


### B. Preparing a limited oauth2.txt.
1. To create the limited oauth2.txt we run the oauth create process and select only the scope we want. It can be done by using this oneliner. Follow the instructions on screen. This will overwrite your oauth2.txt, keeping only limited access.

    ```gam oauth create admin YourAdmin@EmailAddress scopes https://www.googleapis.com/auth/admin.directory.user.readonly```

2. Verify the service account is working as intended. You should see PASS on the scopes.

    ```gam user SomeUserIn@Your.Domain check serviceaccount```


### C. Preparing the gamUploader package.
1. Create a C:\gamUploader folder on your disk. Download the content of the [setup](https://github.com/NoSubstitute/gamUploader/tree/main/setup) dir, from here, to your local C:\gamUploader folder.

1. Copy the newly created limited oauth2.txt and oauth2service.json files to the C:\gamUploader folder.

2. Download the [compiled/gamUploader.exe](https://github.com/NoSubstitute/gamUploader/blob/main/compiled/gamUploader.exe) file to the C:\gamUploader folder. Or compile your own version, from [these instructions](https://github.com/NoSubstitute/gamUploader/wiki/Compile-your-own-gamUploader-(optional)).

3. You are now ready to distribute the C:\gamUploader folder, and you can either push the Office file association through the MDM of your choice, or instruct the user to run the [.reg file in the association dir]((https://github.com/NoSubstitute/gamUploader/blob/main/setup/association/gamUploader_association.reg)) after editing C:\gamUploader\gamUploader.bat, according to your given instructions. (I suggest something along the lines of what I say in 6. below.)

4. Screenshotted versions of the Office file icons are included with the package in the dir gamUploader\icons, and referred to in the .reg file.

5. I have found it easy to use the SFX feature of WinRAR to create an installable package for users, as it will allow me to open the gamUploader.bat after copying the files to C:\gamUploader, so the user can set the proper email address, and then auto-run the .reg file to associate the file types with gamUploader.bat. You may of course choose any tool you wish.

6. You will most likely need to provide some instructions for your users, and I have included my default instructions in the file [WinRAR-SFX-Instructions_for_users-Must_be_edited_if_used.txt](https://github.com/NoSubstitute/gamUploader/blob/main/WinRAR-SFX-Instructions_for_users-Must_be_edited_if_used.txt), which is actually a copy of the RAR SFX command script, and can be inserted there in its entirety. Use and edit as you like, but keep the licence content referring to me as is. Do edit the last bit which refers to your organisation.

7. It's perfectly fine to give your users less information, as some of what I have included is fairly technical, and mainly for your purposes.

8. Do note that the code is only verified to work on recent Windows 10, and will not necessarily work on other versions of Windows. Also, MS Windows Defender doesn't like Python exe-files, so it will most definitely warn and try to quarantine the file. :-)