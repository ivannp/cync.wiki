cync attempts to provide a one-stop solution for users to deal with their cloud data.

# Usage
cync has two operational modes.
* A default mode which provides efficient storage (compression) and more security (encryption)
* A plain mode - cync acts as a command line tool to perform remote file operations

Originally cync was operating only in the default mode. Slowly however users realized that it's nice to be able to perform cloud storage operations from the command line. Hence, the plain mode was born.

## Default Mode
To operate in this mode, cync requires a key. This key is used to encrypt all files stored in the repository. This security is on top of the account security. In other words, even if a malicious third party gains access to the account, they are unlikely to be able to access the file content in the cync repository. What's more important is that if the user looses this key, there is no way to recover the repository files.

For convenience, sync provides a mechanism to generate a new key:

    cync keygen > cync-key.txt

The key is printed in base64 format and can be stored to a file to be consumed later by cync. By default a 256 bit key is generated. Longer keys are of no use, because the currently supported encryption methods all use 256 bit keys.

Once the key is created, it's time to initialize a repository:

    cync init --google-drive /onefolder --key-file cync-key.txt

The **--google-drive** option not only provides the root folder (on Google Drive) for the repository, but also instructs cync to operate in the default mode. To simply list the content of a Google Drive folder:

    cync list --plain-google-drive /

This will produce a listing of the root Google Drive folder.

