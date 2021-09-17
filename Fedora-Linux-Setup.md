# Fedora Linux Setup

1. Install system dependencies as follows:
    ```
    sudo dnf install python pip scons git doxygen make automake gcc gcc-c++ stlink \ 
                openocd kernel-devel boost-devel python3-virtualenv \
                arm-none-eabi-gcc-cs arm-none-eabi-gcc-cs-c++
    ```

    Some users have reported requiring the `pyelftools` package to be installed globally as well. If
    using the "virtual environment" method described below, run the following before continuing:

    ```
    pip install pyelftools
    ```

2. (Optional) Set up a virtual environment

    Rather than installing Python packages globally (for the whole system or for a particular user), you may prefer to install them within a virtual environment to quarantine this project's dependencies. See [here](https://docs.python.org/3/tutorial/venv.html) for more details.

    - Run the following commands to create the virtual environment in your documents folder:
    ```
    cd ~/Documents
    virtualenv taproot_venv
    ```
    This will create a folder called `taproot_venv`. Inside of it are the files we need to "activate" our virtual environment -- this will change some variables so that certain binaries and libraries in our virtual enrironment are used instead of the system-level equivalents. If you are using bash or zsh, run:
    ```
    source taproot_venv/bin/activate
    ```
    If you are using the fish shell, run:
    ```
    source taproot_venv/bin/activate.fish
    ```
    You will need to activate the virtual environment every time you want to work with taproot. In order to deactivate the venv, regardless of what shell you are using, simply run `deactivate`.

3. Install more dependencies by running:
    ```
    pip install modm gdbgui lbuild pyelftools
    ```

## VS Code Setup Guide
1. Install VSCode.

    VSCode can be installed [from microsoft](https://code.visualstudio.com/download); however, I highly recommend installing via flatpak [from Flathub](https://flathub.org/apps/details/com.visualstudio.code) instead. The advantages include ensuring that VS Code runs in a sandbox, and making sure that updates are handled centrally through Flatpak (good practice on Linux), rather than by the application itself.

2. Open the `taproot` folder in VSCode. The first time you try to open this folder, you can start
   VSCode, then in the "Welcome" page, under the "Start" menu, find "Open folder...".
2. When you open up the folder, VSCode should prompt you to install the recommended extensions.
   Click "install recommended extensions". You should now have the "C/C++", "Cortex-Debug", and
   "aruw robot chooser" extensions.
    - If you do not, in extensions: marketplace (to open, type
      <kbd>Ctrl</kbd>+<kbd>shift</kbd>+<kbd>X</kbd>), search "@recommended" and install all under
      "WORKSPACE RECOMMENDED".

