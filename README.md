# RFID-Based Dance Club Attendance & Membership Verification System

## Overview

This project is a low-cost embedded systems prototype designed to improve attendance tracking and membership verification for a student dance club that operates primarily in outdoor, high-traffic environments.

The system uses RFID-based identification, an ESP32 microcontroller, and a small OLED display to provide fast, real-time membership validation and attendance logging. The goal is to reduce check-in congestion, eliminate manual verification errors, and improve operational flow during classes and events.

---

## Problem Statement

Current attendance and membership verification processes in the club face several challenges:

* Manual check-ins slow down class start times
* Outdoor environments make name-based verification inefficient
* High traffic during check-in leads to congestion and confusion
* Staff must manually track attendance and membership status
* Lack of centralized, real-time verification system

This project aims to streamline that process through an automated embedded solution.

---

## Proposed Solution

The system provides a portable check-in station where members can tap an RFID tag or card to verify their membership status.

### Core workflow:

1. User taps RFID card/tag
2. RFID reader captures unique ID
3. ESP32 processes and verifies membership status
4. OLED display shows result (approved/denied + user info)
5. System logs attendance (future phase via cloud database)

---

## Hardware Components

* ESP32 Development Board (WiFi-enabled microcontroller)
* MFRC522 RFID Reader Module
* 1.3” I2C OLED Display (SSD1306)
* RFID cards / key fobs
* Breadboard and jumper wires
* 3D printed enclosure (planned)

---

## Software Stack

* Arduino Framework (C++ based)
* ESP32 Arduino Core
* RFID library (MFRC522)
* OLED display library (SSD1306 / U8g2)
* Future integration: Firebase or Google Sheets API

---

## System Architecture

User → RFID Tap → RFID Reader → ESP32 Processing → Membership Verification → OLED Output + Status Indicator → (Future: Cloud Logging)

---

## Constraints & Design Considerations

* Must operate reliably in outdoor environments
* Must process check-ins quickly (<2 seconds per user target)
* Must remain portable and low-cost
* Must support high user throughput during peak class times
* Must be simple enough for non-technical staff to operate

---

## Project Status

This project is currently in the early prototyping phase.

### Completed:

* Concept development
* System architecture design
* Initial component selection
* Documentation structure setup

### In Progress:

* Hardware procurement
* ESP32 environment setup
* RFID + OLED integration testing

### Planned:

* Membership database integration
* 3D printed enclosure design
* Field testing with club members
* Attendance logging system

---

## Future Enhancements

* Cloud-based membership database (real-time updates)
* QR code backup check-in system
* Attendance analytics dashboard
* Multi-station deployment for larger events
* Mobile admin interface for officers
* Battery-powered portable version

---

## Motivation

This project is being developed as both a practical solution for club operations and a learning platform for embedded systems, IoT development, and real-world engineering design.

It also serves as a stepping stone toward future work in interactive systems, automation, and themed entertainment engineering.

---

## Author

Mathew Ruiz
Aerospace Engineering Student
Project Lead – Dance Club Systems Prototype
