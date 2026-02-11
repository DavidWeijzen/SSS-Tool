# Shamir's Secret Sharing Tool

A GUI-based application that implements Shamir's Secret Sharing (SSS) to split sensitive files into encrypted shares. Reconstruct your original file only when the required threshold of shares are combined.

## Table of Contents

- [What is Shamir's Secret Sharing?](#what-is-shamirs-secret-sharing)
- [How This Program Works](#how-this-program-works)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
  - [Creating Shares](#creating-shares)
  - [Revealing Secrets](#revealing-secrets)
- [Security](#security)
- [License](#license)

## What is Shamir's Secret Sharing?

Shamir's Secret Sharing (SSS) is a cryptographic technique that divides a secret (in this case, a file) into multiple shares with the following properties:

### Key Concepts

- **Secret**: The original sensitive data you want to protect
- **Shares**: Encrypted fragments of your secret
- **Threshold (K)**: The minimum number of shares needed to reconstruct the secret
- **Total Shares (N)**: The total number of shares created

### How It Works

1. **Polynomial Construction**: A random polynomial is generated where:
   - The constant term is your secret
   - The degree is K-1 (where K is your threshold)

2. **Share Generation**: Points are evaluated on this polynomial at different x-coordinates to create N shares. Each share is mathematically independent—you cannot reconstruct the secret with fewer than K shares, no matter how hard you try.

3. **Secret Recovery**: Using Lagrange Interpolation, when you combine K or more shares, you can uniquely reconstruct the polynomial and extract the original secret.

### Example

Imagine you have a secret and want to create 5 shares where any 3 are needed to recover it (5-of-3 scheme):

```
Original File
     ↓
Polynomial with degree 2 (K-1)
     ↓
Evaluate at 5 points → Generate 5 Shares
     ↓
Share 1, Share 2, Share 3, Share 4, Share 5
```

With only 2 shares, there are infinite polynomials that could pass through those points. With 3 or more shares, there's only ONE polynomial that satisfies all points—allowing perfect reconstruction of the original secret.

## How This Program Works

### Architecture

This program combines two technologies:

1. **Shamir's Secret Sharing**: Splits the encryption key into shares
2. **Stream Cipher (SHA-256)**: Encrypts your file with a random key

### Encryption Process (Creating Shares)

```
Your File (any type)
     ↓
[1] Generate random encryption key
     ↓
[2] Encrypt file using XOR with SHA-256 keystream
     ↓
[3] Apply Shamir's Secret Sharing to the key
     ↓
[4] Split key into N shares
     ↓
Share 1.json, Share 2.json, ..., Share N.json
```

Each share file contains:
- The encrypted file data
- A fragment of the encryption key
- Metadata (share ID, threshold, session ID)

### Decryption Process (Revealing Secrets)

```
K or more Share files
     ↓
[1] Extract share fragments
     ↓
[2] Use Lagrange Interpolation to recover encryption key
     ↓
[3] Decrypt file using recovered key
     ↓
[4] Verify file integrity with SHA-256 hash
     ↓
Original File Restored
```

### Security Features

- **Strong Encryption**: 128-bit, 256-bit, or 512-bit encryption keys
- **Cryptographic Hashing**: SHA-256 for file integrity verification
- **Random Key Generation**: Uses Python's `secrets` module for cryptographically secure randomness
- **Session IDs**: Prevents accidental mixing of shares from different encryption sessions
- **Integrity Checks**: Hash verification ensures file wasn't corrupted or tampered with

## Features

✅ **Support for All File Types**: Works with documents, images, audio (FLAC), video, archives, etc.

✅ **Configurable Thresholds**: Choose any N (total shares) and K (required shares) combination

✅ **Multiple Encryption Strengths**: Low (128-bit), Medium (256-bit), or High (512-bit)

✅ **Portable Share Files**: JSON-based format that's easy to store and distribute

✅ **Integrity Verification**: Built-in SHA-256 hash checking

✅ **User-Friendly GUI**: Intuitive tabbed interface for encoding and decoding

✅ **Session Protection**: Session IDs prevent mixing shares from different secrets

## Installation

### Requirements

- **Python 3.7 or higher**
- **tkinter** (usually included with Python)

### Step 1: Clone or Download

Clone the repository or download `SSS-Tool.py`:

```bash
git clone https://github.com/DavidWeijzen/SSS-Tool.git
cd SSS-Tool
```

Or download the file directly from the repository.

### Step 2: Verify Python Installation

```bash
python --version
```

Ensure you have Python 3.7+.

### Step 3: Check tkinter

tkinter is usually included with Python. Verify it's installed:

**On Windows:**
```bash
python -m tkinter
```

**On macOS:**
```bash
python3 -m tkinter
```

**On Linux (Ubuntu/Debian):**
```bash
sudo apt-get install python3-tk
```

If a small window appears, tkinter is installed correctly.

### Step 4: Run the Program

**On Windows:**
```bash
python SSS-Tool.py
```

**On macOS/Linux:**
```bash
python3 SSS-Tool.py
```

The GUI window should open automatically.

## Usage

### Creating Shares

1. **Open the "Create Shares" tab**

2. **Select a file**:
   - Click "Browse" button
   - Choose any file you want to protect (documents, images, audio, etc.)

3. **Configure settings**:
   - **Total Shares (N)**: How many shares to create (2-20)
   - **Required to Reveal (K)**: Minimum shares needed to recover the file (2-N)
   - **Encryption Strength**: 
     - Low (128-bit): Fast, suitable for non-critical data
     - Medium (256-bit): Balanced security (recommended)
     - High (512-bit): Maximum security for sensitive data

4. **Generate shares**:
   - Click "GENERATE SHARES"
   - Select a folder to save the share files
   - Each share is saved as a JSON file (e.g., `myfile_share_1.json`)

5. **Distribute shares**:
   - Store shares in different secure locations
   - You only need K shares to recover the file
   - Even if someone gets K-1 shares, they cannot access your file

### Example Scenario

Create a 7-of-4 scheme:
- Generate 7 total shares
- Need any 4 shares to recover the file
- Can lose up to 3 shares and still recover the file

```
Total Shares: 7
Required Shares: 4
```

This provides both redundancy (can lose 3 shares) and security (4 shares can't be easily stolen).

### Revealing Secrets

1. **Open the "Reveal Secret" tab**

2. **Load shares**:
   - Click "+ Add Share File"
   - Select share files (you need at least K shares)
   - Status will show progress: "Need 2 more share(s) to reveal"

3. **Check status**:
   - Once you have K or more shares, the status turns green: "Shares collected. READY"
   - The "REVEAL SECRET" button becomes enabled

4. **Recover your file**:
   - Click "REVEAL SECRET"
   - Choose where to save the recovered file
   - The original file is restored with automatic integrity verification

5. **Clear shares**:
   - Click "Clear All" to remove all loaded shares and start fresh

## Security Considerations

### Best Practices

1. **Use High Encryption for Sensitive Data**: 512-bit encryption provides maximum security

2. **Choose Appropriate Thresholds**: 
   - 5-of-3: 5 shares, need 3 (lose up to 2 shares)
   - 7-of-4: 7 shares, need 4 (lose up to 3 shares)
   - 10-of-6: 10 shares, need 6 (lose up to 4 shares)

3. **Geographic Distribution**: Store shares in different physical locations

4. **Secure Storage**: Use encrypted drives or safes for share files

5. **Backup Shares**: Keep backups of critical shares

### What Shamir's Secret Sharing Does NOT Protect Against

- **Physical theft of all shares**: If someone steals K or more shares, they can recover the file
- **Share file corruption**: Damaged share files cannot be recovered (but redundancy helps)
- **Cryptanalysis of SHA-256**: If SHA-256 is broken, encryption is compromised

### What It DOES Protect Against

- **Partial theft**: Stealing K-1 or fewer shares reveals nothing
- **Accidental loss**: You can lose N-K shares and still recover the file
- **Social engineering**: No single person holding one share can decrypt the file
- **Tampering detection**: Hash verification detects modified files

## File Format

### Share File Structure

Each `*.share` share file contains:

```json
{
    "share_id": 1,
    "share_val_hex": "0x2a4f8c...",
    "threshold": 3,
    "session_id": "abc123de",
    "encrypted_data": "base64_encoded_encrypted_file_data",
    "encryption_strength": 32
}
```

- `share_id`: Identifies which share (1 to N)
- `share_val_hex`: The polynomial evaluation (in hexadecimal)
- `threshold`: Required shares to reveal
- `session_id`: Prevents mixing shares from different secrets
- `encrypted_data`: The encrypted file (same in all shares)
- `encryption_strength`: Key length in bytes (16, 32, or 64)

## Troubleshooting

### "Could not decode" Error

**Cause**: Wrong shares, corrupted files, or share mismatch

**Solution**:
- Ensure you're loading shares from the same encryption session
- Check that you have at least K shares
- Verify share files aren't corrupted

### "Integrity Check Failed" Error

**Cause**: File was corrupted or tampered with during decryption

**Solution**:
- Try again with different shares
- Verify share files weren't modified
- Check hash if available

### tkinter Not Found

**Solution**:
- **Windows**: Reinstall Python with "tcl/tk and IDLE" checked
- **macOS**: `brew install python-tk@3.9` (adjust version)
- **Linux**: `sudo apt-get install python3-tk`

### File Too Large

**Performance Note**: While the program supports any file size, very large files (>100 MB) may take longer to encrypt/decrypt due to the cryptographic operations. Start with smaller files for testing.

## License

This program is free software licensed under the **GNU General Public License v3.0** (GPLv3).

You are free to:
- Use the software for any purpose
- Modify and distribute the code
- Study how it works

With the condition that:
- You must share any modifications under the same license
- You must provide the source code
- You must include the original license

See LICENSE file for full details.

## Author

**David Weijzen**

## Contributing

Contributions are welcome! Feel free to:
- Submit pull requests

## Disclaimer

This tool is provided as-is without any warranty. Users are responsible for:
- Keeping share files secure
- Backing up important shares
- Understanding the security implications
- Verifying their specific use case

**For mission-critical applications**, consult with security professionals and conduct your own security audits.

---
