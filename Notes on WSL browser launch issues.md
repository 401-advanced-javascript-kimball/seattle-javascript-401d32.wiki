# Notes on WSL Browser Launch Issues

Some changes have been made to recent versions of react-scripts that impact how `npm run start` will attempt to open the app page in your browser on WSL systems.

This will work correctly for version 3.2.0 if your linux environment variable `BROWSER` points to the browser process as it would appear via the mounted Windows volume as follows:

```bash
export BROWSER='/mnt/c/Program Files (x86)/Google/Chrome/Application/chrome.exe'
```

This is broken in react-scripts version 3.3.0!

Relevant code and modules are:
* react-scripts
  * react-dev-utils - `openBrowser()`
    * Which uses the `open` npm module
