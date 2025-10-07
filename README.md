# macos-pkg-base

A good base for creating your own macOS Installer Packages!

## WORK IN PROGRESS! Not yet productive

## Description

If you are in need to create a PKG Installer capable of giving the user some context about the installation (e.g. having a link opening a preference pane at the end of a completed installation), this is for you.

Original use case was to have a working macOS Installer available for [**Velociraptor**](https://docs.velociraptor.app/docs/deployment/clients/#macos).

## Prerequisites (and how to install them)

The building process is based on munkipkg and uses yq for parsing YAML-files.
Install them as follows:

- For **yq**, just use brew: `brew install yq`
- For **munkipkg**:

  - Make sure Python is installed by running `python3 --version`
  - Install the `munkipkg`-binary to a folder of your choice and make sure it's in your PATH.
    The following example downloads munkipkg to `~/.local/bin/munkipkg` and makes it executable:

    ```bash
    curl -fsSL "https://raw.githubusercontent.com/munki/munki-pkg/refs/heads/main/munkipkg" \
    -o "$HOME/.local/bin/munkipkg"
    chmod +x "$HOME/.local/bin/munkipkg"
    ```

  - Visit [munki/munki-pkg](https://github.com/munki/munki-pkg) additional information

## How it works

The plain repo consists of just a bunch of example files.
In essence, these files are the most important ones:

- `make_pkg.sh`: The build script to automate the steps necessary for building your PKG
- `pkg-root/build-info.yaml`: The building instructions munkipkg and make_pkg.sh use for building the PKG
- `pkg-root/dist`: Folder to store additional files for customizing the Installer UI
- `pkg-root/payload`: Contains the files to be packaged
  - Ensure that the target path is reflected here, e.g. if you want to install something into `/Applications`, add a folder _Applications_ and drop your files into that folder.
- `pkg-root/scripts`: Place your `preinstall` or `postinstall` scripts here (without any extensions)
