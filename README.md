# Linux Mail Server

## Project Overview

Deployment of a self-hosted email server using Ubuntu Server and VMware Workstation.

The infrastructure allows local users to send, receive and access emails through a webmail interface.

## Technologies Used

- Ubuntu Server
- Postfix (SMTP)
- Dovecot (IMAP / POP3)
- Apache
- PHP
- MariaDB
- Roundcube Webmail
- OpenSSL / TLS
- VMware Workstation

## Architecture

- Server hostname: mail.lab.local
- Domain: lab.local
- Server IP: 192.168.159.10
- Users: Alice and Bob

## Architecture Diagram

![Mail Server Architecture](screenshots/01-architecture.png)

## Main Features

- Local email communication.
- SMTP mail transfer using Postfix.
- IMAP and POP3 access using Dovecot.
- Webmail interface using Roundcube.
- TLS encryption for secure connections.
- User authentication.

## Project Structure

- documentation/: Project report and presentation.
- screenshots/: Screenshots of implementation and tests.
- configuration/: Sanitized configuration examples.

## Installation

See the documentation folder for installation and configuration steps.

## Testing

The project includes tests for:
- Mail server services.
- User authentication.
- Webmail access.
- Local email delivery.

## Limitations

This project is designed for a local laboratory environment.
It is not configured for public Internet email delivery.

## Author

Seifeddine Naili

Computer Engineering Student – Networks and Systems

