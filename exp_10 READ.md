# EXPERIMENT 10: Web-Based HMI for Smart Automation

## Aim
To design and demonstrate a browser-based Human Machine Interface (HMI) displaying real-time process values, machine status indicators, alarms, and operator control commands.

## Project Overview
This project demonstrates a web-based HMI for smart industrial automation using an ESP32 microcontroller, MQTT communication, and a browser-based dashboard.

The interface allows operators to monitor furnace operating conditions, observe temperature variations, check machine status, and issue control commands remotely.

**Live Website:** https://minors-212224080033.vercel.app/

## Technologies Used
- ESP32 Microcontroller
- MQTT Communication Protocol
- EMQX Cloud MQTT Broker
- Web-Based HMI Dashboard
- HTML, CSS and JavaScript
- Arduino IDE
- Browser-based monitoring

## System Architecture

```text
       ESP32 Microcontroller
                |
                | MQTT
                |
          EMQX Cloud
                |
                |
        Web-Based HMI
                |
        Browser Dashboard
                |
       Operator Interaction
                |
         Control Commands
                |
          EMQX Cloud
                |
                |
          ESP32 Control
```

## HMI Tag Configuration

| Tag | Description | Data Type |
|---|---|---|
| machine/run | Machine operating status | Boolean |
| machine/count | Production/workpiece count | Integer |
| machine/temp | Process temperature | Float |
| machine/cmd | Operator control command | String |
| machine/alarm | Alarm indication | Boolean/String |

*The tag names above represent the experiment's logical tag structure. Actual MQTT topic names should match the implemented firmware and dashboard configuration.*

## Main Features

1. Real-time process monitoring.
2. Temperature display.
3. Machine RUN/STOP status indication.
4. Operator START, STOP and RESET commands.
5. Alarm and fault monitoring.
6. Browser-based access.
7. MQTT-based communication.

## Procedure

1. Configure the ESP32 microcontroller for process data acquisition.
2. Configure the MQTT broker and communication credentials.
3. Establish communication between the ESP32 and MQTT broker.
4. Configure the HMI dashboard to receive process data.
5. Display temperature and machine operating status.
6. Implement operator control commands.
7. Test the dashboard using the browser.
8. Verify that process values and status indicators update correctly.

## Expected Output

The browser displays an HMI dashboard containing live process values, temperature information, machine status, alarm indications and operator control options.

## Safety Considerations

- Operator commands must be validated before execution.
- Interlocks must be implemented in the controller.
- The HMI must not act as the only safety protection.
- Testing should be performed using a safe demonstration setup.

## Result

A browser-based HMI for smart automation is demonstrated using ESP32, MQTT communication and a web dashboard. The system provides process monitoring, status visualization and operator command functionality.

## Live Demonstration

**Website:** https://minors-212224080033.vercel.app/

---

**Experiment:** 14  
**Subject:** Smart Applications Laboratory  
**Project:** Web-Based HMI for Smart Automation
