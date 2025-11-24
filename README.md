WEBSITE STATUS CHECKER - README

Overview
This tool is a lightweight Bash-based website status checker designed to quickly verify whether URLs are responding correctly. It supports checking a single website or bulk URL scanning from a file. The script uses HTTP response codes to determine website availability and displays clean, colorized output.

Features
- Simple and fast website status checking
- Supports single URL scanning
- Supports batch scanning from file
- Colorized output for readability
- Shows full HTTP status codes
- Error handling for invalid or unreachable URLs
- Works on any Linux-based system with curl installed

Requirements
- Bash
- curl installed
- Internet connection

Installation
1. Clone the repository:
   git clone https://github.com/yourusername/website_status_checker.git

2. Navigate to the directory:
   cd website_status_checker

3. Make the script executable:
   chmod +x website_status_checker.sh


Usage
# Check a single website
./website_status_checker.sh

# Check multiple websites from a file
(enter file name when asked)
file.txt format:
https://google.com
https://example.com
https://github.com


Output Example
✔ https://google.com ishlayapti (200 OK)
✖ https://abc123.com javob bermadi
⚠ https://example.com status: 301


Disclaimer
Use this tool responsibly and only for legal monitoring purposes.
Do not scan websites without permission.

Author
Rustamov Abubakrsiddiq
