# macOS PKG Base

A good base for creating your own macOS Installer Packages!

## WORK IN PROGRESS — Not yet production ready

## Description

If you need to create a PKG Installer that can give the user some context about the installation (for example, showing a link that opens a preference pane after a completed installation), this is for you.

Original use case was to have a working macOS Installer available for [**Velociraptor**](https://docs.velociraptor.app/docs/deployment/clients/#macos).

## Prerequisites (and how to install them)

The building process is based on munkipkg and uses yq for parsing YAML files.
Install them as follows:

- For **yq**, use brew:

  ```bash
  brew install yq
  ```

- For **munkipkg**:

  - Make sure Python is installed by running:

    ```bash
    python3 --version
    ```

  - Install the `munkipkg` binary to a folder of your choice and make sure it's in your PATH.
    The following example downloads munkipkg to `~/.local/bin/munkipkg` and makes it executable:

    ```bash
    curl -fsSL "https://raw.githubusercontent.com/munki/munki-pkg/refs/heads/main/munkipkg" \
      -o "$HOME/.local/bin/munkipkg"
    chmod +x "$HOME/.local/bin/munkipkg"
    ```

  - Visit [munki/munki-pkg](https://github.com/munki/munki-pkg) for additional information.

## How it works

The repo contains example files that demonstrate the essential pieces.
The most important files are:

- `make_pkg.sh`: Build script to automate steps for building your PKG
- `pkg-root/build-info.yaml`: Build instructions used by munkipkg and make_pkg.sh
- `pkg-root/dist`: Folder to store additional files for customizing the Installer UI
- `pkg-root/payload`: Contains the files to be packaged
  - Ensure that the target path is reflected here, e.g. if you want to install something into `/Applications`, add a folder _Applications_ and drop your files into that folder.
- `pkg-root/scripts`: Place your `preinstall` or `postinstall` scripts here (without any extensions)
