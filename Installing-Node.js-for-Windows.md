## Simplified Instructions for Installing NVM, Node.js, and NPM for Windows 💻

> Source: [Node.js on Windows Documentation](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows)

**1. Download the NVM for Windows installer:**
* Visit the [nvm-windows GitHub releases page](https://github.com/coreybutler/nvm-windows/releases).
* Download the latest version of `nvm-setup.zip`.

**2. Install NVM:**
* Extract the downloaded .zip file.
* Run `nvm-setup.exe` to start the installation.

**3. Verify the installation:**
* Open Command Prompt and type: `nvm ls`
* This will list the versions of Node.js currently installed via NVM (it may show none if none are installed yet).

**4. Install Node.js:**
* To install the latest version of Node.js, run: `nvm install latest`
* (To install a specific version, refer to [Step 7 in the official documentation](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows).)
* (For using a specific version in a project, refer to [Step 10 in the official documentation](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows).)

## Fixing Node.js Installation Issues 🔥
> If Node.js is not recognized after installation, follow these additional steps:

**5. Check Node.js version:**
* Run: `node -v`
* If you get the error: `'node' is not recognized as an internal or external command`, it means Node.js is not properly linked in your PATH.

**6. Activate NVM:**
* Type the following to ensure NVM is managing Node.js correctly: `node on`

**7. Verify the active Node.js version:**
* Check if Node.js is currently being used by running: `nvm current`

**8. Confirm Node.js is in the system PATH:**
* Run: `echo %PATH%`
* Ensure the Node.js path (e.g., C:\Program Files\nodejs) is included in the output.

**9. Check if NPM is installed:**
>  NPM is included with Node.js installation, let's check!
* Verify NPM is installed with: `npm -v`