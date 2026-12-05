# wb-token-export

wb-token-export reads the encrypted sign-in data of WorkBuddy desktop. The tool writes a JSON file. The magpie workbuddy plugin imports this file.

## Warning

Protect the JSON file. The file contains access tokens and refresh tokens. Do not send the file to other persons.

After the import, sign in again on WorkBuddy desktop. magpie renews the token during the import. This action signs out the desktop client.

## Requirements

- Windows 10 or Windows 11.
- WorkBuddy desktop with an active sign-in.
- Node.js 18 or later. If Node.js is not present, the tool uses the Electron runtime of WorkBuddy.

## Run the tool

Open a terminal in this directory. Run this command:

```bat
wb-token-export.cmd
```

The tool writes `workbuddy-signin-<timestamp>.json` in the current directory.

To write a different file, run:

```bat
wb-token-export.cmd -o my-signin.json
```

## Options

| Option | Function |
| --- | --- |
| `-o`, `--out FILE` | Write the JSON to FILE. Use `-` for standard output. |
| `--file PATH` | Read the sign-in file at PATH. |
| `--exe PATH` | Use the WorkBuddy executable at PATH. |
| `--verify` | Check the account list after export. The tool does not change tokens. |
| `--allow-stale` | Export the data even if the access token is expired. |
| `--json` | Write a summary to standard error as JSON. |
| `-h`, `--help` | Show the help text. |
| `-V`, `--version` | Show the version. |

## Import the JSON file

1. Open magpie.
2. Select Accounts.
3. Select Add WorkBuddy.
4. Select Import accounts from a file.
5. Select the JSON file that the tool wrote.

magpie renews the token with WorkBuddy before it imports the account.

## Troubleshooting

### Error: "The key payload is not JSON"

WorkBuddy 5.12 and later use a launcher at the install root. The launcher writes log lines to standard output. The line starts with `activation-log launch version=...`. The launcher also starts the real application as a child process, and the parent does not receive the standard output of the child process.

The tool handles this condition. Version 1.0.1 and later do these steps:

1. Use the real application at `versions\<version>\WorkBuddy-app.exe`. The tool does not use the launcher.
2. Write the key payload to a temporary file. The tool does not read the key payload from standard output. The tool deletes the temporary file at the end.

If the error occurs, update the tool, then run the tool again. To select the application file manually, use the option `--exe`.

The tool reports the application file that it used. Look at the output line that starts with `客户端`, or at the key `exe` in the `--json` summary.

### The output file goes to the WorkBuddy install directory

The launcher starts the real application as a child process. The launcher also changes the working directory of the child process to `versions\<version>`. The tool uses the working directory of the child process for relative paths.

Version 1.0.2 and later read the environment variable `WB_TOKEN_EXPORT_CWD`. The file `wb-token-export.cmd` sets this variable to the directory that you started the command in. If you start the Electron binary directly, set the variable before you start the tool:

```bat
set WB_TOKEN_EXPORT_CWD=%CD%
```

### Options that a launcher ignores

The launcher does not wait for the child process. The launcher always exits with code 0, and it does not pass the standard output of the child process to its parent. Do not use the launcher to run scripts that report their result on standard output or with the exit code. Use `versions\<version>\WorkBuddy-app.exe` for these scripts.
