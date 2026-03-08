![SenseBrutor logo](https://github.com/andreuDAM4/SenseBrutor/blob/main/src/main/resources/images/titulosensebruto1r.png)
# SenseBrutor User Manual

- [Introduction](#introduction)
- [Getting Started](#getting-started)
    - [Requirements](#requirements)
    - [Installing and Running the app](#installing-and-running-the-app)
    - [Login](#login)
- [Features](features)
    - [Downloading media](#downloading-media)
    - [Media Library](#media-library)
    - [Settings](#settings)
    - [About](#about)
    - [Other Features](#other-features)
- [Troubleshooting](#troubleshooting)
- [Resources](#resources)


***
## Introduction
SenseBrutor is an application that allows you to download video and audio files to your computer. You can download them directly from popular video platforms, or you can check what other users have uploaded to our shared server. What’s more, you can also upload your media so others can find them.

This app is for users who want to enjoy music without ads and wish to share it with others.

[*Back to top*](#sensebrutor-user-manual)

***
## Getting Started

### Requirements
To run this application, you need:

* **Java 24** or later
* Apache **Maven**
* **Git**
* Dependencies: 
    * **Jackson Core 3.0.0-rc4**: should be automatically downloaded when building the project
    * **Jackson Databind 3.0.0-rc4**: should be automatically downloaded when building the project
    * **DIMediaNetPollingComponent**: if this dependency does not work, please check the [Troubleshooting](#troubleshooting) section
* **yt-dlp**: can be downloaded from [here](https://github.com/yt-dlp/yt-dlp)
* Recommended: an IDE, in our case **Apache NetBeans 27**

[*Back to top*](#sensebrutor-user-manual)

---

### Installing and Running the app

* Clone the repository to your computer.
The easiest way to do so is to:
1. Open the repository page
2. Click on the green button **Code** 
<img src="https://drive.google.com/uc?id=156-vF1dBKp4YY04u6WKMhhlxTeLOLXWW" width=50%>

3. Copy the link to the repository by clicking on the corresponding symbol or by selecting the URL and using key combination **Ctrl + C**
<img src="https://drive.google.com/uc?id=1I8Q2ZYBleT_PndVmBFxfw7gBg3N_brwm" width=50%>

4. Then, clone the repository using your IDE. For example, if using NetBeans, go to **Team > Git > Clone...**
<img src="https://drive.google.com/uc?id=1Uxwpf0dLjFKFgLBxj4qLyyML_0cgQqUU" width=50%>

5. Set up the cloning preferences. First, add the URL to the repository. Then, if you want to access with your GitHub account, introduce your credentials. If not, you will access anonymously. You might configure a proxy for access, but this step is not necessary. Finally, select the folder where this repository should be saved. 

6. Next, select which branch you would like to clone. As of 08/03/26, there is only one branch available.
7. Finally, make sure that all previous information is correct (**Parent Directory, Clone name, Checkout Branch**) and give it a remote name. Press **Finish** button to clone the repository.

<img src="https://drive.google.com/uc?id=1a7i2af8t5Dqh48uHFZBi8ebTe7V2Blds" width=50%>


***If using a different IDE, please refer to their corresponding guides to clone a project***


* Run the app

1. Run the app by running your project. You can either press the corresponding button (see below), use the key **F6** or go to the menu item **Run > Run project**
<img src="https://drive.google.com/uc?id=1qhfpo00MmScTqu_vJza79_tzRx7cZqob" width=50%>

[*Back to top*](#sensebrutor-user-manual)

--- 
### Login
<img src="https://drive.google.com/uc?id=1tZ9b5WYnSyjEE4fC3J1gTlp-IEIF6o7r" width=40%>

To log into your account:
1. Write your email on the **Email** box
2. Write your password on the **Contraseña** box
3. If you want to keep logged in, select the checkbox **Recordarme**
4. Press the button **Entrar**

[*Back to top*](#sensebrutor-user-manual)

***
## Features

### Downloading Media
<img src="https://drive.google.com/uc?id=1V9xi20FerR664MbBu6mHaSRzNbPiZk-7" width=40%>

Once you log into the application, you access the download panel. Before starting your download, check the Settings panel to ensure that all information is correct. You can learn more about this screen [here](#settings).

Then, to download your media:
1. Paste de URL to your media on the corresponding text field.
2. Choose the format you wish to download (Best, MP4 or MP3) from from the **Formato** drop down menu.
3. Press **Descargar** button
4. Wait until the progress bar reaches 100% and you get the following message: **Finalizado**
5. A new button will appear, **Reproducir**. Press it to play the media with the default app in your computer for the chosen format.

<img src="https://drive.google.com/uc?id=1JoorFhjdJWh6pmnAc-4DxJzaZ0u7_2mM" width=40%>

If you have trouble with your download, visit the [Troubleshooting](#troubleshooting) section.

[*Back to top*](#sensebrutor-user-manual)

---

### Media Library
<img src="https://drive.google.com/uc?id=1uQmOfK_postNK5LGX8-PVP9o9X8Itdey" width=40%>

In this screen you can interact with all the available media, both locally and in the server. You will be able to see all the media, filter it and upload and download any media you wish. 

1. **Filters**: you can filter media by its location, format or name:
    * **Filter by location**: Select the location from the drop down menu: **All, Local, Remote or Both**. Both will show files that are present both locally and in the server. 
    <img src ="https://drive.google.com/uc?id=1faaDcBjJakrAynSrp_RFewmeO2nWAncf" width=40%>

    * **Filter by format**: Choose from the list what format you want to filter by. *Note: this feature will be updated to only show media types*
    <img src ="https://drive.google.com/uc?id=1Sj_Zhv9M6Z6fGvrSd0qOPzWGKA9CzXzk" width=40%>

    * **Filter by name**: Write in **Buscar por nombre** the filename you want to search. Results will appear as you write.
    <img src ="https://drive.google.com/uc?id=1JR1kybfrW2Eo819xUvqbFJvUUa_oNAT8" width=40%>

2. **Upload**: You can upload local files to the server. To do so:

    <img src="https://drive.google.com/uc?id=1UR3ri8uuQOe3F6m8_-dNIP0x3CpRaujW" width=40%>

    1. Select a local file.
    2. Press **Subir**
    3. Once the upload is finished, will receive a confirmation message.

3. **Download**: You can download remote files to your personal computer. To do so:

    <img src="https://drive.google.com/uc?id=1Kj3Ozb4o3QHLSw1PZZwLjE7cxcYbAbOK" width=40%>

    1. Select a remote media file. 
    2. Press **Descargar**.
    3. Once the download is finished, you will receive a confirmation message.

4. **Delete**: Delete a file from your computer by:

    <img src="https://drive.google.com/uc?id=12JAPAjRc-2P_IY6mBEAjnDRogD8BQc1B" width=40%>
    
    1. Select a local file.
    2. Press **Eliminar**.
    3. A confirmation message will pop up. If you wish to continue, press **Yes**.
    4. Once the file has been deleted, you will receive a confirmation message.

[*Back to top*](#sensebrutor-user-manual)

---

### Settings
To access the settings, go to **Editar > Configuración**.

<img src="https://drive.google.com/uc?id=1R7PNMcbzZlH_xF-2efoRDJFmWASzy412" width=30%>

Once there, you can find the following options:

1. **Save To...**: Choose a directory to save your files to. To do so, click on **Seleccionar carpeta**. Notice how you can see on the white text field the currently selected folder. 
<img src="https://drive.google.com/uc?id=1rdx33JaGg2aQC6F3GElsWgIX2di_kAQi" width=40%>

2. **Create m3u file**: Select this checkbox if you wish to create a playlist. 
<img src="https://drive.google.com/uc?id=13BMXFvOGX2RPheaePWXPgiDBPANsNy_Y" width=40%>

3. **Limit download speed**: Select desired maximum download speed in KB/s. If you select 0, your download speed will be unlimited.
<img src="https://drive.google.com/uc?id=1puWQmMNxjGCuq1iPdg3wB0lSN_M97U3S" width=40%>

4. **yt-dlp path**: Click on **Seleccionar carpeta** and choose the yt-dlp.exe file so the application can download the requested media. Notice how you can see on the white text field the currently selected file.
<img src="https://drive.google.com/uc?id=1pWZPi_Klse76TIrtGW2_963FUOSyliZA" width=40%>

[*Back to top*](#sensebrutor-user-manual)

---

### About
<img src="https://drive.google.com/uc?id=1sayOWhlb9ycUufHTNJTpMo-KeHoy2_o0" width=40%>

To access extra information about the app:
1. Go to **Ayuda** on the menu bar
2. Click on the option **Acerca de**

[*Back to top*](#sensebrutor-user-manual)

---
### Other Features
* Log out: to log out, go to **Archivo > Cerrar sesión**
<img src="https://drive.google.com/uc?id=1-nkE2Xk8e_tXV3ggZIAv5MzSKprqQy5G" width=40%>

* Exit: to exit the application, go to **Archivo > Salir**
<img src="https://drive.google.com/uc?id=1HyWGSrCKpX55XcOKcTnEVtYYB4RsmgiG" width=40%>

[*Back to top*](#sensebrutor-user-manual)

***
## Troubleshooting

### DIMediaNetPollingComponent can't be found
If your app is unable to find the DIMediaNetPollingComponent, go to its [GitHub page](https://github.com/andreuDAM4/SenseBrutorDIMediaNetPollingComponent) and add the project manually to your IDE. To do so, follow the same steps as in [Installing and Running the app](#installing-and-running-the-app).

### Download not working
<img src="https://drive.google.com/uc?id=1M3ueaah9JvWyfD7biOrqxjV42tJg1Ui3" width=20%>

If you get an error message after pressing the **Descargar** button, make sure that the application can find yt-dlp on your computer. To do so, first download yt-dlp from [here](https://github.com/yt-dlp/yt-dlp). Then, go to [Settings](#settings) and choose the right path to the program. 

[*Back to top*](#sensebrutor-user-manual)

***
## Resources
[Basic Syntax](https://www.markdownguide.org/basic-syntax/)

[Extended Syntax](https://www.markdownguide.org/extended-syntax/)

[How to Add an Image from Google Drive to GitHub Readme.md: Fixing Shared Link Display Issues](https://www.codestudy.net/blog/add-image-to-github-readme-md-from-google-drive/#step-by-step-conversion)

[How to Resize an Image in Github README.md (i.e. Github Flavored Markdown)](https://gist.github.com/stevecondylios/dcadb4fc73e63f27a3bbcf17e52058bf)

[Mastering User Manual Creation: Your Step-by-Step Guide](https://www.dewstack.com/blog/mastering-user-manual-step-by-step-guide)
