# Static Analysis

- Technique of analyzing the suspect file without executing it
- Extracting useful information from the binary

### Determining the File Type

- Helps determine the target OS and architecture
- File extension alone is not the sole indicator of file type

### Using Manual Method

- Look for file signature in hex editor

### Using Tools

- File identification tools like the file utility for Linux

### Using Python

- Python-magic module install
- [https://github.com/ahupp/python-magic](https://github.com/ahupp/python-magic)

# Fingerprinting the Malware

- Generating the cryptographic hash values
- Use for hash values
  - Identifying based on filename is ineffective because multiple filenames will exist when the hash value would be the same
  - Dynamic analysis

### Using Tools to Generate

- Linux has CLI tools like md5sum, sha256sum, etc.
- Windows tools like HashMyFiles can be found

### Using Python

- Hashlib module