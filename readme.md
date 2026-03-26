# 💶 EuroGuard: Euro Banknote Validator

A lightweight, modern, and elegant client-side web application designed to verify the authenticity of Europa Series Euro banknotes. By leveraging the European Central Bank's (ECB) serial number checksum algorithm, this tool detects invalid formats, flags potential counterfeits, and identifies the exact printing facility of the banknote.

## ✨ Features

* **Checksum Verification:** Instantly calculates the digital root of the serial number to verify authenticity against the expected control code.
* **Printing Facility Identification:** Extracts and displays the printing origin (e.g., *Germany — Bundesdruckerei* or *France — Banque de France*) based on the serial number's prefix.
* **Modern UI/UX:** Features a beautiful, responsive card-based interface with premium typography (*DM Sans, DM Mono, Cormorant Garamond*) and dynamic visual feedback for valid, invalid, and warning states.
* **Zero Dependencies:** Built entirely with plain HTML, custom CSS properties, and Vanilla JavaScript. No external libraries, frameworks, or build tools required.
* **Privacy First:** 100% client-side processing. No serial numbers are stored or sent to any server.

## 🚀 Usage

Since the project uses no external dependencies or build steps, running it is incredibly simple:

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/euroguard.git](https://github.com/yourusername/euroguard.git)