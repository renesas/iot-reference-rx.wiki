# Welcome to the AWS IoT Reference for Renesas RX MCUs
[English](https://github.com/renesas/iot-reference-rx/wiki/Home)(This page) / [日本語](https://github.com/renesas/iot-reference-rx/wiki/Home)

# Overview
The Renesas RX family prepares evaluation boards and FreeRTOS projects certified by AWS Partner Device.
You can start developing IoT devices smoothly by using FreeRTOS projects ported to the RX family.
* This wiki shows the following information
	* How to use FreeRTOS projects on the certified device  
	* How to use AWS cloud services such as data visualization from sensor, or OTA
	* Technical Information

# Reference
* The latest Application Note(APN), seminar and related information : [Renesas Official Web](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/cloudsolutions)  
* Blogs & News for RX cloud solutions : [Click Here](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/cloudsolutions#news_blog_posts)

# Contents
1. [Getting Started with IoT Device Developments with the RX Family](#getting-started-with-iot-device-developments-with-the-rx-family)
1. [Certified evaluation board by AWS](#certified-evaluation-board-by-aws)
1. [Tutorial](#tutorial)
1. [FreeRTOS Related External Links](#freertos-related-external-links)
1. [Old Repository Info](#old-repository-info)

# Certified evaluation board by AWS
In the RX family, the devices in the table below have acquired AWS Partner Device certification.   
note:The version of FreeRTOS supported is different for each device.  
　Latest FreeRTOS programs for RX : [Renesas GitHub](https://github.com/renesas/iot-reference-rx)    
　Information before Oct 31, 2022 : [Old Renesas GitHub > Release](https://github.com/renesas/amazon-freertos/releases)

| MCU | Boards | Wi-Fi | Ether | LTE CAT-M1 | AWS Partner Device Catalog | Getting Start Gude | Startup APN for IoT development |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| RX65N | [CK-RX65N](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/ck-rx65n-cloud-kit-based-rx65n-mcu-group) | - | Supported | Supported | [Link](https://devices.amazonaws.com/detail/a3G8a00000Et8xUEAR/Renesas-CK-RX65N) | [Link](https://www.renesas.com/document/qsg/rx65n-connecting-aws-cloud-freertos-getting-started-guide-ck-rx65n) | [Link](https://www.renesas.com/document/qsg/ck-rx65n-sim-activation-creating-trial-account-and-using-dashboard-getting-started-guide-ck-rx65n) |
| RX65N | [RX65N CloudKit](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx65n-cloud-kit-renesas-rx65n-cloud-kit) | Supported | - | - | [Link](https://devices.amazonaws.com/detail/a3G0h000000P0lFEAS/RX65N-Cloud-Kit) |  [Link](https://www.renesas.com/document/qsg/connecting-aws-cloud-freertos-getting-started-guide-renesas-rx65n-cloud-kit-rev100) | <- |
| RX65N | [Renesas Starter Kit+ for RX65N-2MB](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx65n-2mb-starter-kit-plus-renesas-starter-kit-rx65n-2mb) | - | Supported | - | [Link](https://devices.amazonaws.com/detail/a3G0L00000AAOkeUAH/Renesas-Starter-Kit-for-RX65N-2MB) |  [Link](https://www.renesas.com/document/qsg/connecting-aws-cloud-freertos-getting-started-guide-renesas-starter-kit-rx65n-2mb-rev100) | <- |
| RX72N | [RX72N Envision Kit](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx72n-envision-kit-rx72n-envision-kit) | Supported(*) | - | - | [Link](https://devices.amazonaws.com/detail/a3G0h00000E1zpfEAB/RX72N-Envision-Kit) |  [Link](https://www.renesas.com/document/qsg/connecting-aws-cloud-freertos-getting-started-guide-renesas-rx72n-envision-kit-rev100) | <- |
| RX671 | [Renesas Starter Kit+ for RX671](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx671-starter-kit-plus-renesas-starter-kit-rx671) | Supported(*) | - | - | [Link](https://devices.amazonaws.com/detail/a3G0h00000E20zqEAB/Renesas-Starter-Kit-for-RX671) |  [Link](https://www.renesas.com/document/qsg/getting-started-renesas-starter-kit-rx671) | <- |

Note: Requires [Wi-Fi Pmod expansion board](https://www.renesas.com/products/microcontrollers-microprocessors/ra-cortex-m-mcus/wi-fi-pmod-expansion-board-80211bgn-24g-wi-fi-pmod-expansion-board)(Requires purchase addtionally)

# Tutorial
1. [Register device to AWS IoT](https://github.com/renesas/iot-reference-rx/wiki/Register-device-to-AWS-IoT)
1. [Creating and importing a FreeRTOS project](https://github.com/renesas/iot-reference-rx/wiki/Creating-and-importing-a-FreeRTOS-project)  
 [Importing a FreeRTOS project(zip)](https://github.com/renesas/iot-reference-rx/wiki/Creating-and-importing-a-FreeRTOS-project#importing-a-freertos-project)  
 [Create a new FreeRTOS project](https://github.com/renesas/iot-reference-rx/wiki/Creating-and-importing-a-FreeRTOS-project#create-a-new-freertos-project) 
1. [Configure the FreeRTOS project to connect to AWS IoT Core](https://github.com/renesas/iot-reference-rx/wiki/Configure-the-FreeRTOS-project-to-connect-to-AWS-IoT-Core) 
1. [Execute Amazon FreeRTOS project and connect RX devices to AWS IoT](https://github.com/renesas/iot-reference-rx/wiki/Execute-Amazon-FreeRTOS-project-and-connect-RX-devices-to-AWS-IoT)


# FreeRTOS Related External Links(aws.com)
1. [Amazon FreeRTOS](https://aws.amazon.com/freertos/)
1. [Getting Started with FreeRTOS](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-getting-started.html)
1. [Amazon FreeRTOS Documents](https://docs.aws.amazon.com/freertos/)
	1. [Amazon FreeRTOS UserGuide](https://docs.aws.amazon.com/freertos/latest/userguide/index.html)
	1. [Amazon FreeRTOS API Reference](https://docs.aws.amazon.com/freertos/latest/lib-ref/index.html)
	1. [FreeRTOS kernel fundamentals](https://docs.aws.amazon.com/freertos/latest/userguide/dev-guide-freertos-kernel.html)

# Old Repository Info
For information older than FreeRTOS project v202107.00-rx-1.0.1 for RX, please refer to the following GitHub.  
[Renesas amazon-freertos GitHub](https://github.com/renesas/amazon-freertos)
