# はじめに
本項では、RXファミリ向けFreeRTOSプロジェクトでAWS IoT Coreに接続するための方法を紹介します。

# RXファミリ向けFreeRTOSプロジェクトの設定方法
AWS IoT Coreへの接続には、証明書及び鍵情報が必要となります。  
FreeRTOSプロジェクトに証明書及び鍵情報を設定する方法は、以下いずれかでご確認ください。
* サンプルコード・アプリケーションノート(APN)をご利用の場合、同梱のドキュメントを参照ください
* AWS Partner Device認定済みプログラムをご使用の場合、各ボード用のGettingStartGudeを参照ください
* CK-RX65Nをご利用の場合、以下の動画からも設定方法をご確認いただけます  
[FreeRTOS Tutorial (2/3) CK-RX65N: Setting up the Program](https://youtu.be/ylGbX33LKac?t=284)  
[![alt設定](http://img.youtube.com/vi/ylGbX33LKac/0.jpg)](https://youtu.be/ylGbX33LKac?t=284)

# セキュリティに関する Amazon からの重要なメッセージ
* 「モノの証明書」と「プライベートキー(秘密鍵)」は、AWS接続のための「アカウント名」「パスワード」に相当するデータです
* これらは厳重に管理されるべきです
* Amazon FreeRTOS の[ソースコード](https://github.com/aws/amazon-freertos/blob/master/demos/common/include/aws_clientcredential_keys.h)にも以下のように記されています
```
/* The constants above are set to const char * pointers defined in aws_dev_mode_key_provisioning.c,
 * and externed here for use in C files.  NOTE!  THIS IS DONE FOR CONVENIENCE
 * DURING AN EVALUATION PHASE AND IS NOT GOOD PRACTICE FOR PRODUCTION SYSTEMS 
 * WHICH MUST STORE KEYS SECURELY. */
```
* このセキュリティリスクは、ルネサス独自のハードウェアセキュアIP [Trusted Secure IP](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx-security-solutions#rx%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3)で対策可能です
* GR-ROSEに搭載されているRX65Nは[Trusted Secure IP](https://www.renesas.com/jp/ja/about/press-center/news/2017/news20171113.html)内蔵品です
* 輸出規制該当品のため需要者特定が必要ですが、[ルネサス技術お問い合わせ窓口](https://www.renesas.com/jp/ja/support/contact.html)に問い合わせることで[Trusted Secure IPドライバ](https://www.renesas.com/jp/ja/products/software-tools/software-os-middleware-driver/security-crypto/trusted-secure-ip-driver.html)を提供可能です
* また、Amazon FreeRTOS内蔵の mbed TLS の Trusted Secure IP対応カスタム版(開発中) も合わせて提供可能です
* RX65N@120MHz Trusted Secure IPでSSL/TLSのTLS_RSA_WITH_AES_128_CBC_SHAをアクセラレートし 40Mbps 程度の性能を確認(詳細評価中)しております

# Amazon FreeRTOSを実行し、RX65NをAWS IoTに接続する
[Amazon FreeRTOSを実行し、RX65NをAWS IoTに接続する](https://github.com/renesas/amazon-freertos/wiki/Amazon-FreeRTOS%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%97%E3%80%81RX65N%E3%82%92AWS-IoT%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B)
