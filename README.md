# AppiBridgeBox (ABB)

> The turn-key, open-source bridge connecting your tests with mobile devices.

<p align="center">
  <img src="[LINK_TO_YOUR_LOGO_ON_GITHUB.png]" alt="AppiBridgeBox Logo" width="300px"/>
</p>

## Overview

AppiBridgeBox (ABB) is an open-source solution designed to provide a seamless, reliable, and easy-to-deploy bridge between your test environment and real mobile devices. ABB combines the power of **Appium** with efficient, dedicated hardware (like a Mini-PC), offering a "Plug & Test" experience for mobile automation.

Instead of managing complex dependencies and device configurations on your local machine, you simply plug the mobile devices into the ABB Node, and ABB handles the connection to the Appium ecosystem.

## Key Features

- **✅ Dedicated HW Node:** Run your mobile automation infrastructure on a dedicated, minimal hardware endpoint (e.g., Intel NUC).
- **✅ Plug & Play:** Automate device connection management. Plug in a device, and ABB registers it automatically.
- **✅ Appium Integration:** Built for seamless compatibility with Appium server, allowing you to use your preferred client libraries.
- **✅ Multi-Device Support:** Manage multiple Android devices connected to a single node.
- **✅ Status Monitoring:** Built-in web interface (optional) to view connected devices, resource usage, and active sessions.
- **✅ Completely Open Source:** Modify, deploy, and contribute freely under the [MIT] License.

## Use Cases

- **CI/CD Mobile Pipelines:** Run stable tests in your CI environment without configuring build agents as mobile nodes.
- **Distributed Device Farms:** Build your own, private device lab using scattered ABB nodes.
- **Simplified Local Development:** Free up your local machine by offloading device management to an ABB node.

## Quick Start (Preview)

*Note: ABB is currently in [ALPHA/BETA/ACTIVE DEVELOPMENT].*

### Prerequisites

- A supported Mini-PC / dedicated system (x86_64).
- Root access / Docker.
- Mobile devices (due to restrictions only Android is supported) and necessary USB cables.

### Installation

ABB is easiest to deploy via Docker Compose:

```bash
# Clone this repository
git clone [https://github.com/](https://github.com/)[YOUR_USERNAME]/AppiBridgeBox.git
cd AppiBridgeBox

# Adjust the configuration in config.yaml
# (e.g., set up device connection strings, Appium URLs)

# Start ABB with Docker Compose
docker-compose up -d
