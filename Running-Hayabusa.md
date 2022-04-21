## Caution: Anti-Virus/EDR Warnings

You may receive warning from anti-virus or EDR when trying to run hayabusa. These are false positives so you may need to configure your security products to allow running hayabusa. If you are worried about malware, please check the hayabusa source code and compile the binaries yourself.

## Windows

In Command Prompt or Windows Terminal, just run the 32-bit or 64-bit Windows binary from the hayabusa root directory. 
Example: `hayabusa-1.2.0-windows-x64.exe`

## Linux

You first need to make the binary executable. 

```bash
chmod +x ./hayabusa-1.2.0-linux-x64
```

Then run it from the Hayabusa root directory:

```bash
./hayabusa-1.2.0-linux-x64
```

## macOS

From Terminal or iTerm2, you first need to make the binary executable.

```bash
chmod +x ./hayabusa-1.2.0-mac-intel
```

Then, try to run it from the Hayabusa root directory:

```bash
./hayabusa-1.2.0-mac-intel
```

On the latest version of macOS, you may receive the following security error when you try to run it:

![Mac Error 1 EN](https://github.com/Yamato-Security/hayabusa/raw/main/screenshots/MacOS-RunError-1-EN.png)

Click "Cancel" and then from System Preferences, open "Security & Privacy" and from the General tab, click "Allow Anyway".

![Mac Error 2 EN](https://github.com/Yamato-Security/hayabusa/raw/main/screenshots/MacOS-RunError-2-EN.png)

After that, try to run it again.

```bash
./hayabusa-1.2.0-mac-intel
```

The following warning will pop up, so please click "Open".

![Mac Error 3 EN](https://github.com/Yamato-Security/hayabusa/raw/main/screenshots/MacOS-RunError-3-EN.png)

You should now be able to run hayabusa.