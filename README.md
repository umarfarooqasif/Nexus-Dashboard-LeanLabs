# Nexus Dashboard

A web dashboard for GenieACS-managed networks, adapted by Lean Labs from Mostech's GACS Dashboard.

Nexus brings device monitoring, network topology and MikroTik integration into one interface. It also supports optional Telegram notifications.

## Features

- Device inventory and detailed device views
- Network topology maps with editable links
- GenieACS and MikroTik integration
- Telegram notifications

## Screenshots

![Dashboard](./preview/dashboard.png)

![Network topology](./preview/map.png)

![Devices](./preview/device.png)

## Requirements

- Existing GenieACS installation
- PHP 8.3+, Composer 2.8+
- Apache or Nginx
- MySQL 5.7+ or MariaDB 10.3+

## Configuration

Configure the database and application settings using the supplied configuration files and environment example. Install Composer dependencies and complete initialization in a restricted environment. Configure GenieACS, MikroTik and optional Telegram integration through the settings interface.

Replace default credentials, disable the initialization endpoint after setup, restrict management API access and use HTTPS before deployment.

## Project status

Based on GACS Dashboard v1.1.0-beta. The screenshots show the inherited interface. This adaptation has not been independently security-audited.

## License and credits

Originally developed by Mostech, copyright 2025 Mostech. Adapted and presented by Lean Labs / Farooq Industries.

Distributed under the [MIT License](./LICENSE), with original copyright and attribution retained.
