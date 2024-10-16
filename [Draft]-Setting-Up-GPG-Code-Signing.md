# Code Signing

> [!IMPORTANT]
> We'll enable code signing after formal launch, but the requirement is on hold for now.

We use GPG code signing to verify the integrity and authenticity of our Git commits. Signed commits provide extra security because they mean that changes have come from trusted sources and haven't been tampered with. This helps consumer teams better trust the codebase and improves our transparency, security, and accountability.

## Setting Up Code Signing

### Step 1: Install GPG

If you don’t already have GPG installed, you can use Homebrew (on macOS) or the appropriate method for your OS:

```brew install gnupg```

For other platforms, visit [GnuPG's download page](https://gnupg.org/download/).

### Step 2: Generate a New GPG Key

Run the following command to generate a new GPG key:

```gpg --full-generate-key```

- Select the default key type (Ed25519 and Curve25519) by pressing `Enter`.
- Choose key validity (recommended: `0` for never expiring).
- Enter your name and the email address you use for Git commits.
- Set a secure passphrase when prompted.

### Step 3: List Your GPG Keys

Once the key is generated, list it to get the key ID:

``gpg --list-secret-keys --keyid-format LONG``

You will see output like this:

```
---------
sec ed25519/1234567898765432 2024-10-12 [SC] 
    1234567890123456789012341212121212121212
uid [ultimate] Your Name <your.email@its.ny.gov> 
ssb cv25519/894E7FA0CA8DE647 2024-10-12 [E]
```
The part after `ed25519/` (in this case, `1234567898765432`) is your **key ID**.

### Step 4: Configure Git to Use Your GPG Key

Tell Git to use your new GPG key for signing commits:

```git config --global user.signingkey <YourKeyID>```

Replace `<YourKeyID>` with the long key ID you obtained in the previous step.

### Step 5: Enable GPG Signing for All Commits

To sign all commits by default, run:

``git config --global commit.gpgSign true``

### Step 6: Add Your GPG Key to GitHub (or other Git providers)

You need to let GitHub know about your GPG key so it can verify your signed commits.

1. Export your GPG public key:

   ``gpg --armor --export <YourKeyID>``

   This will print your public key. Copy the entire output.

2. Go to your GitHub account settings, under **[SSH and GPG keys](https://github.com/settings/keys)**.
3. Click **New GPG Key**, paste your public key, and click **Add GPG Key**.

### Step 8: Configuring VSCode

If you're using VSCode, you'll need to set it up with GPG for signed commits. 

1. **Make sure GPG is in your path**

   Make sure GPG is installed and accessible from your terminal. If running `gpg --version` works from VSCode's integrated terminal, you're good to go.

2. **Configure VSCode to use GPG**

   VSCode may use the internal Git environment, so you might need to point it to your GPG key manually. Add the following setting to your **settings.json**:

   Open VSCode settings:

   - Mac: `Cmd + ,`
   - Windows/Linux: `Ctrl + ,`
   
   Then search for **settings.json** and add the following under user settings:

   ```json
   "git.enableCommitSigning": true
   ```

   You may also find a checkbox for **Git: Enable Commit Signing** that you can check to enable.

3. **Mac Users: Configure the GPG TTY environment**

On macOS, you may also need to let VSCode know how to handle GPG passphrase prompts. Add the following line to your terminal profile (e.g., ~/.bashrc or ~/.zshrc):

```bash
export GPG_TTY=$(tty)
```

4. **Restart VSCode**

After configuring, restart to apply the changes. VSCode should now work properly with GPG-signed commits.

### Step 7: Test Your Setup

Now, make a commit with GPG signing enabled:

```git commit -S -m "Your commit message"```

You should see something like this:

```
[master abc1234] Your commit message 1 file changed, 1 insertion(+) 
gpg: Signature made with EDDSA key ID 9FED938356A75CFE 
gpg: Good signature from "Your Name <your.email@its.ny.gov>"
```