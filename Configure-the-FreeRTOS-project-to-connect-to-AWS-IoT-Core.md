# Introduction
This section shows how to connect to AWS IoT Core with a FreeRTOS project for the RX family.

# How to configure a FreeRTOS project for the RX Family
The first, you need to prepare the “certificate” and “Private Key” to connect to AWS IoT Core.  
These data use as account name and password when IoT devices connect to the AWS.  
Please refer to either of the following information on how to set up the certificate and key data for your FreeRTOS project.  

* For Sample Code or Application Notes (APN)  
Please refer to the included documentation
* For AWS Partner Device certified programs  
Please refer to GettingStartGude for each board
* For CK-RX65N users  
The following video also shows how to set up the CK-RX65N.   
[FreeRTOS Tutorial (2/3) CK-RX65N: Setting up the Program](https://youtu.be/ylGbX33LKac?t=284)  
[![alt設定](http://img.youtube.com/vi/ylGbX33LKac/0.jpg)](https://youtu.be/ylGbX33LKac?t=284)

# Important Security Messages from AWS
* "Certificate" and "Private Key (private key)" are the data equivalent to "Account Name" and "Password" for AWS connection.
* These should **be kept secure.**
* Amazon FreeRTOS [code](https://github.com/aws/amazon-freertos/blob/master/demos/common/include/aws_clientcredential_keys.h) also notes the following.
```
/* The constants above are set to const char * pointers defined in aws_dev_mode_key_provisioning.c,
 * and externed here for use in C files.  NOTE!  THIS IS DONE FOR CONVENIENCE
 * DURING AN EVALUATION PHASE AND IS NOT GOOD PRACTICE FOR PRODUCTION SYSTEMS 
 * WHICH MUST STORE KEYS SECURELY. */
```
* Renesas proprietary hardware secure IP ["Trusted Secure IP"](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx-security-solutions#rx%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3) can solve these security risks without external devices.
* RX65N mounted on CK-RX65N is a built-in [Trusted Secure IP](https://www.renesas.com/about/press-center/news/2017/news20171113.html) product.

* For more information : [Trusted Secure IP Driver](https://www.renesas.com/products/software-tools/software-os-middleware-driver/security-crypto/trusted-secure-ip-driver.html)

# Execute Amazon FreeRTOS project and connect RX devices to AWS IoT
Please refer the detail procedure in [Execute Amazon FreeRTOS project and connect RX devices to AWS IoT](https://github.com/renesas/amazon-freertos/wiki/Execute-Amazon-FreeRTOS-project-and-connect-RX-devices-to-AWS-IoT)
