# Raksha-Net Simulation

Raksha-Net is an Enhanced Range Protocol Simulator designed to demonstrate resilient communication networks during emergency scenarios where traditional infrastructure might fail.

## 🚀 Key Features

* **Auto-Healing Mesh**: A simulation showing how the network can automatically deploy repair nodes (drones) to bridge broken links in a communication chain.
* **Data Mule Logic**: Simulates "mules" (moving nodes) that physically carry data packets between disconnected victims and authorities.
* **Dead Man's Switch**: An automated SOS feature that triggers if a user (victim) stops interacting with their device for a set period.
* **Real-time Visualization**: An interactive map area displaying range pulses for BLE and Wi-Fi, packet transmissions, and rescue team deployments.

## 🛠️ Tech Stack

* **Frontend**: Vanilla HTML5, CSS3, and JavaScript
* **Icons**: FontAwesome 6.4.0 (loaded via CDN)
* **Logic**: Custom JavaScript Engine handling node physics, waypoint movement, and packet transmission logic

## 🕹️ Available Scenarios

1. **Chain/Auto-Healing**: Tests the system's ability to detect mesh breaks and deploy reinforcements.
2. **Mule (Motion)**: Demonstrates volunteer nodes moving through different waypoints to relay SOS signals.
3. **Deadman**: Simulates monitoring for unconscious or trapped victims.
