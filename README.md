# cleanNodeModules

A bash script to automatically clean up old `node_modules` folders from your development projects.

## Overview

This script helps you reclaim disk space by removing `node_modules` directories that haven't been modified in a specified number of days. It's particularly useful for developers who work on multiple Node.js projects and want to keep their system clean.

## Features

- 🚀 **Safe defaults**: Operates on `~/webdev` folder by default (not your home directory)
- ⏰ **Configurable age**: Delete folders older than N days (default: 60 days)
- 📂 **Custom paths**: Specify any directory to clean
- 🔧 **Easy installation**: One-command install to `~/bin` with alias
- 🎯 **Smart targeting**: Only removes top-level `node_modules`, not nested ones
- 📋 **Clean output**: Shows only which projects were cleaned, not every file

## Installation

### Quick Install
```bash
./cleanNodeModules --install
```

This will:
- Copy the script to `~/bin/cleanNodeModules`
- Add alias `cnm` to your `~/.bashrc`
- Make it globally available

After installation, restart your shell or run:
```bash
source ~/.bashrc
```

## Usage

### Basic Usage
```bash
# Clean node_modules older than 60 days in ~/webdev
cnm

# Or use the full command
cleanNodeModules
```

### Advanced Usage
```bash
# Clean node_modules older than 30 days
cnm --days 30

# Clean a specific directory
cnm --path /path/to/projects

# Combine options
cnm --days 90 --path /home/user/projects

# Show help
cnm --help
```

## Options

| Option | Description | Default |
|--------|-------------|---------|
| `--days N` | Delete folders older than N days | 60 |
| `--path PATH` | Search in specified directory | `~/webdev` |
| `--install` | Install script to ~/bin and add alias | - |
| `--help, -h` | Show help message | - |

## Examples

### Example Output
```bash
$ cnm --days 30
Searching for node_modules folders older than 30 days in: /home/user/webdev
==============================================
Deleted node_modules in: ./project-a
Deleted node_modules in: ./project-b/frontend
Deleted node_modules in: ./old-project
==============================================
Cleanup complete!
```

### Common Use Cases

1. **Weekly cleanup**:
   ```bash
   cnm --days 7
   ```

2. **Clean specific project folder**:
   ```bash
   cnm --path ~/Documents/client-projects
   ```

3. **Conservative cleanup** (only very old folders):
   ```bash
   cnm --days 120
   ```

## How It Works

The script uses the `find` command to locate `node_modules` directories that:
- Are older than the specified number of days (based on modification time)
- Are not nested inside other `node_modules` folders
- Exist in the specified search path

For each matching directory, it:
1. Displays the project path where `node_modules` was found
2. Removes the entire `node_modules` directory and its contents

## Safety Features

- **Safe default path**: Uses `~/webdev` instead of current directory to prevent accidental home directory cleanup
- **Targeted deletion**: Only removes `node_modules` folders, not other directories
- **Clear feedback**: Shows exactly which projects were affected
- **No nested cleanup**: Avoids removing `node_modules` inside other `node_modules`

## Requirements

- Bash shell
- Standard Unix utilities (`find`, `rm`, `grep`)
- Write access to target directories

## Troubleshooting

### Script not found after installation
Make sure `~/bin` is in your PATH. Add this to your `~/.bashrc`:
```bash
export PATH="$HOME/bin:$PATH"
```

### Permission denied
Make sure the script is executable:
```bash
chmod +x ~/bin/cleanNodeModules
```

### Alias not working
Restart your shell or run:
```bash
source ~/.bashrc
```

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve this script.

## License

This script is provided as-is under the MIT License. Use at your own risk.

---

**⚠️ Warning**: This script permanently deletes files. Make sure you understand what directories will be affected before running it. Always test with `--help` first to understand the current configuration.