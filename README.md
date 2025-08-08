# PhoneInfoga CLI Build – OSINT Phone Number Scanner

[![License](https://img.shields.io/github/license/sundowndev/phoneinfoga)](https://github.com/sundowndev/phoneinfoga/blob/master/LICENSE)
[![Go](https://img.shields.io/badge/Built%20With-Go-blue)](https://golang.org/)

## Project Overview

This is a **CLI-only build** of [PhoneInfoga](https://github.com/sundowndev/PhoneInfoga), an advanced information gathering tool for scanning international phone numbers using **Open Source Intelligence (OSINT)**.

It allows you to find out details such as:
- Whether the number is valid
- Line type (mobile, landline, VoIP)
- Carrier info
- Geolocation (approximate)
- Online presence (Google dorking, social footprints)

---

## Objectives

- Use PhoneInfoga in command-line mode without the web interface.
- Conduct phone number footprinting and OSINT analysis.
- Understand how to build and customize Go-based OSINT tools.

---

## Features

- International phone number validation
- Number type and carrier detection
- Integration with third-party services (NumVerify, OVH, Google Search, etc.)
- CLI-only interface for fast, lightweight scanning

---

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/sundowndev/phoneinfoga.git
cd phoneinfoga
````

### 2. Remove Web UI dependency
To build CLI-only, delete or comment out the embed/web UI parts:
```bash
rm web/client.go
# Then edit web/server.go to remove or comment out registerClientRoutes()
```

### 3. Build the CLI tool
```bash
mkdir -p bin
go build -o ./bin/phoneinfoga ./main.go
```

>  Make sure Go is installed. If not, install it via: [https://go.dev/doc/install](https://go.dev/doc/install)

---

## Usage

```bash
./bin/phoneinfoga scan -n "+23480xxxxxxxx"
```

Example output may include:

* Validity: ✅
* Line Type: Mobile
* Carrier: Airtel Nigeria
* Country: Nigeria 🇳🇬
* Related links: Google search, social media footprint

---

## Resources

* [Official Repo](https://github.com/sundowndev/PhoneInfoga)
* [PhoneInfoga Wiki](https://github.com/sundowndev/PhoneInfoga/wiki)
* [Common OSINT Tools](https://osintframework.com/)

---

## Author

Modified and built by **[Checo132](https://github.com/Checo132)**
For OSINT research and cybersecurity internship purposes.

---

## License

This project is licensed under the MIT License — see the [LICENSE](https://github.com/sundowndev/phoneinfoga/blob/master/LICENSE) file for details.

---

Would you like me to auto-generate and upload this as `README.md` for you to include directly in your repo?
```
