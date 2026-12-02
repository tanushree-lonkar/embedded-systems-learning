# IoT Based Smart Shopping Trolley with Automatic Billing System

## Introduction
This project aims to automate product identification and billing using RFID technology.

## Components Used
- ESP32 Development Board
- RFID RC522 Reader
- RFID Tags
- 16x2 I2C LCD
- Buzzer

## Working
1. Every product is assigned a unique RFID tag.
2. The RC522 reader scans the tag.
3. ESP32 identifies the product using its stored UID.
4. The LCD displays the product name, price and total bill.
5. The buzzer indicates a successful scan.

## Features
- Automatic product identification
- Real-time billing
- Product count display
- Unknown RFID tag detection

## Future Scope
- UPI payment integration
- Mobile application
- Cloud-based inventory management
