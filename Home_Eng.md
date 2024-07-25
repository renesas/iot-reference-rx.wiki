# Welcome to the AWS IoT Reference for Renesas RX MCUs
[English](https://github.com/renesas/iot-reference-rx/wiki/Home)(This page) / [日本語](https://github.com/renesas/iot-reference-rx/wiki/Home)  
1. [Tutorial](#tutorial)
1. [TroubleShooting](#TroubleShooting)

The Renesas RX family prepares evaluation boards and FreeRTOS projects certified by AWS Partner Device.  
Please refer to the figure below for the various solutions offered by the RX Family in conjunction with the AWS Cloud.

```mermaid
flowchart TD
classDef blue fill:#06418c,stroke:#fff,stroke-width:2px,color:#fff
    Start(Development of IoT devices using RX)
    Start -->|Step1|CK
subgraph CK[Trial connection to AWS Cloud]
    KitPage[Learn about and purchase<br>the CK-RX65N<br> - Wi-Fi and Ethernet -]:::blue
        click KitPage "https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/ck-rx65n-cloud-kit-based-rx65n-mcu-group"
    KitPage --> Step1[Trial connecting to AWS<br>with a dashboard demo for CK-RX65N]:::blue
        click Step1 "https://www.renesas.com/document/qsg/aws-cloud-connectivity-ck-rx65n-v2-wi-fi-da16600-getting-started-guide"
end
    CK --> |Step2|FreeRTOS
subgraph FreeRTOS[IoT device development]
    GSG[Getting Start Guide]:::blue
        click GSG "https://github.com/renesas/iot-reference-rx/blob/main/Getting_Started_Guide.md"
    GSG --- MQTT[MQTT]:::blue
        click MQTT "https://github.com/renesas/iot-reference-rx/blob/main/Getting_Started_Guide.md#step-4-run-demos"
    GSG --- OTA[OTA]:::blue-.-OTA_Video[Video]:::blue
        click OTA "https://github.com/renesas/iot-reference-rx/blob/main/Getting_Started_Guide.md#step-4-3-run-pubsubmqtt-with-over-the-airota-update-sample-project"
        click OTA_Video "https://www.renesas.com/show-video/nojs/25541551"
    GSG --- Fleet[Fleet<br>Provisioning]:::blue-.-Fleet_Video[Video]:::blue
        click Fleet "https://github.com/renesas/iot-reference-rx/blob/main/Getting_Started_Guide.md#step-4-2-run-pubsubmqtt-with-fleet-provisioning-sample-project"
        click Fleet_Video "https://www.renesas.com/show-video/nojs/25461716"
    GSG --- TSIP[TLS with<br>TSIP]:::blue
        click TSIP "https://github.com/renesas/iot-reference-rx/blob/main/Getting_Started_Guide.md#step-4-4-run-pubsubmqtt-with-over-the-airota-update-sample-project-tls-with-tsip"
end

    FreeRTOS --- |Various solutions to support development|items

subgraph items[Collateral]
    direction RL
    subgraph APN
        2nd[2ndry Device<br>Update]:::blue
            click 2nd "https://www.renesas.com/document/scd/rx65n-group-sample-code-ota-update-secondary-device-amazon-web-services-use-freertos-rev200"
        FWUP[FW Update FIT]:::blue
            click FWUP "https://www.renesas.com/document/apn/rx-family-firmware-update-module-using-firmware-integration-technology-application-notes"
    end
    subgraph Tool
        QE[QE for OTA]:::blue
            click QE "https://www.renesas.com/software-tool/qe-ota-development-assistance-cloud"
    end
    subgraph Wiki[This Wiki]
        Tutorial
        TroubleShooting
        info[Useful Information]
    end
end

```

# Reference
* The latest Application Note(APN), seminar and related information : [Renesas Official Web](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/cloudsolutions)  

# Tutorial
For the latest information on using Free RTOS projects for RX, please refer to the [Getting Start Guide](https://github.com/renesas/iot-reference-rx/blob/main/Getting_Started_Guide.md).  
If you would like to learn more about the various settings in AWS and operating procedures in e² studio, please also check the following tutorials.    
1. [Register device to AWS IoT](https://github.com/renesas/iot-reference-rx/wiki/Register-device-to-AWS-IoT)
1. [Creating and importing a FreeRTOS project](https://github.com/renesas/iot-reference-rx/wiki/Creating-and-importing-a-FreeRTOS-project)  
 [Importing a FreeRTOS project(zip)](https://github.com/renesas/iot-reference-rx/wiki/Creating-and-importing-a-FreeRTOS-project#importing-a-freertos-project)  
 [Create a new FreeRTOS project](https://github.com/renesas/iot-reference-rx/wiki/Creating-and-importing-a-FreeRTOS-project#create-a-new-freertos-project) 
1. [Configure the FreeRTOS project to connect to AWS IoT Core](https://github.com/renesas/iot-reference-rx/wiki/Configure-the-FreeRTOS-project-to-connect-to-AWS-IoT-Core) 
1. [Execute Amazon FreeRTOS project and connect RX devices to AWS IoT](https://github.com/renesas/iot-reference-rx/wiki/Execute-Amazon-FreeRTOS-project-and-connect-RX-devices-to-AWS-IoT)

# TroubleShooting
Please refer to the [TroubleShooting](https://github.com/renesas/iot-reference-rx/blob/main/Getting_Started_Guide.md#troubleshooting).

# FreeRTOS Related External Links(aws.com)
1. [Amazon FreeRTOS](https://aws.amazon.com/freertos/)
1. [Getting Started with FreeRTOS](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-getting-started.html)
1. [Amazon FreeRTOS Documents](https://docs.aws.amazon.com/freertos/)
	1. [Amazon FreeRTOS UserGuide](https://docs.aws.amazon.com/freertos/latest/userguide/index.html)
	1. [Amazon FreeRTOS API Reference](https://docs.aws.amazon.com/freertos/latest/lib-ref/index.html)
	1. [FreeRTOS kernel fundamentals](https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-kernel.html)
