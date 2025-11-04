# HBOM Exploration

## Component 1: ESP32-S3 Microcontroller

- **Manufacturer**: Espressif Systems
- **Chip family**: ESP32-S3

### Known Vulnerabilities and Risks

#### CVE-2025-53540 - CSRF Vulnerability in Firmware Update Endpoints Allows Remote Code Execution [1]

- **Published**: July 7, 2025
- **Affected**: arduino-esp32 (Arduino core for ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6, ESP32-H2)
- **Description**: Several Over-The-Air (OTA) update examples and the HTTPUpdateServer implementation are vulnerable to Cross-Site Request Forgery (CSRF). The update endpoints accept POST requests for firmware uploads without CSRF protection, allowing an attacker to upload and execute arbitrary firmware, resulting in remote code execution (RCE).
- **Fixed in**: Version 3.2.1

#### CVE-2024-45798 - Multiple Poisoned Pipeline Execution (PPE) Vulnerabilities [2]

- **Published**: September 17, 2024
- **Description**: The arduino-esp32 continuous integration (CI) system is vulnerable to multiple Poisoned Pipeline Execution (PPE) vulnerabilities:
  - **GHSL-2024-169**: Code injection vulnerability in the `tests_results.yml` workflow
  - **GHSL-2024-170**: Environment variable injection vulnerability

---

## Component 2: INA226 Voltage/Current Sensor

- **Manufacturer**: Texas Instruments
- **Part Number**: INA226

### Known Vulnerabilities and Risks

#### I2C Bus Communication Vulnerabilities

The INA226 communicates via I2C protocol, which has inherent security weaknesses:

- **No encryption**: All data transmitted over I2C is in plaintext and can be easily eavesdropped with a logic analyzer.
- **No authentication**: Any device on the I2C bus can impersonate another device.
- **Man-in-the-Middle attacks**: Hardware trojans can be inserted on the I2C bus to intercept or modify data.

#### AmpereBleed - Current-Based Side-Channel Attack

- **Type**: Power side-channel attack exploiting INA226 sensors
- **Discovery**: Academic research paper demonstrating novel attack vector [3]
- **Description**: AmpereBleed is a current-based side-channel attack that exploits widely available INA226 sensors in ARM-FPGA System-on-Chips (SoCs). The attack leverages the INA226's high-precision current measurement capabilities to observe power consumption patterns of victim circuits.

**Attack Capabilities**:
- Achieves **261× greater variations** to victim activities compared to traditional ring oscillator (RO) circuits
- **Fingerprints Deep Neural Network (DNN) models** on the Xilinx Deep Learning Processor Unit (DPU) with **99.7% accuracy**
- **Distinguishes Hamming weights of RSA-1024 keys**, enabling cryptographic key extraction

---

## Component 3: RX8130CE Real-Time Clock Module

- **Manufacturer**: Epson
- **Part Number/Family**: RX8130CE

### Known Vulnerabilities and Risks

- **No specific CVEs**: No CVE entries exist for the RX8130CE chip itself in vulnerability databases.

#### I2C Protocol Vulnerabilities

Like the INA226, the RX8130CE uses I2C communication and is subject to the same protocol-level vulnerabilities:

- Eavesdropping on time synchronization data
- Tampering with time/date settings
- Clock signal manipulation attacks
- Bus denial of service

---

## References
[1] “CVE-2025-53540.” https://www.cve.org/CVERecord?id=CVE-2025-53540, 2025. Accessed: 2025-11-03.

[2] “CVE-2024-45798.” https://www.cve.org/CVERecord?id=CVE-2024-45798, 2024. Accessed: 2025-11-03.

[3] Zhang, X., Yang, Y., Zou, J., Shen, Q., Zhang, Z., Gao, Y., Wu, Z., & Carlson, T. E. (2025). AmpereBleed: Exploiting On-chip Current Sensors for Circuit-Free Attacks on ARM-FPGA SoCs. In *2025 62nd ACM/IEEE Design Automation Conference (DAC)* (pp. 1-7). DOI: 10.1109/DAC63849.2025.11132575