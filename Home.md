# Welcome to the AWS IoT Reference for Renesas RX MCUs
[English](https://github.com/renesas/iot-reference-rx/wiki/Home_Eng)/ [日本語(本ページ)](https://github.com/renesas/iot-reference-rx/wiki/Home)

# はじめに
Renesas RXファミリでは、AWS Partner Device認定を取得した評価ボードおよびFreeRTOSプロジェクトをご用意しています。  
RXファミリ向けにポーティングしたFreeRTOSプロジェクトを活用いただくことで、スムーズなIoT機器開発を実現できます。  
本Wikiでは、AWSクラウドサービスやFreeRTOSに関連したRXファミリでのIoT機器開発に役立つ情報を掲載しています。
* 本Wikiでは、RXファミリマイコンを使ったIoT機器開発について、以下の内容を紹介しています
	* AWSデバイス認定取得済みFreeRTOSプロジェクトの使用方法
	* AWSクラウドサービスを活用したセンサデータ可視化、OTA等のソリューション
	* 各種技術情報

# 最新情報
* 最新のAPN・セミナ情報やAzureRTOS関連情報は、[＜Renesas公式ページ＞](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/cloudsolutions)をご参照ください  
* ブログ＆ニュースは、[＜コチラ＞](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/cloudsolutions#%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9%EF%BC%86%E3%83%96%E3%83%AD%E3%82%B0)からチェックください


# 目次
1. [RXファミリでIoT機器開発をはじめよう](#rxファミリでiot機器開発をはじめよう)
1. [AWS FreeRTOS対応IoT機器開発向け評価キット](#aws-freertos対応iot機器開発向け評価キット)
1. [チュートリアル](#チュートリアル)
1. [トラブルシューティング](#トラブルシューティング)
1. [FreeRTOS 関連外部リンク集](#freertos-関連外部リンク集)
1. [リアルタイムOS解説動画](#リアルタイムos解説動画)
1. [旧リポジトリ情報](#旧リポジトリ情報)

# RXファミリでIoT機器開発をはじめよう
RXファミリでは、IoT機器開発に役立つ様々なソリューションをご用意しています。  
以下図より、必要な情報へアクセスください。  
※リンククリック時に「このコンテンツはブロックされています」と表示されたり、上手くリンク先に飛べない場合、  
リンクを右クリック->「新しいタブで開く」でリンクを開いてください。
```mermaid
flowchart TD
classDef blue fill:#06418c,stroke:#fff,stroke-width:2px,color:#fff
    A[What will you learn?]
    A -->|How to<br/>Connect AWS| F[In what way?]
    A -->|How to<br/>visualize data| G(Check This Page):::blue
    A -->|How to<br/>OTA| H[In what way?]
    H -->|Understand<br/>how it works|I(Check This Page):::blue
    H -->|Automate and ease <br/>OTA|J[Using QE for OTA]:::blue
    H -->|Need to learn OTA<br/>for 2nd devices|I(Check This Page):::blue
    F -->|Set up<br/>Manually| B(Using the GettingStartGude):::blue
    F -->|How to use<br/>AWS Trial Account| E[Application Note]:::blue
    click B "https://github.com/renesas/iot-reference-rx/wiki/RXクラウドソリューション一覧#getting-start-gude"
    click G "https://github.com/renesas/iot-reference-rx/wiki/RXクラウドソリューション一覧#data-visualization-in-the-cloud"
    click I "https://github.com/renesas/iot-reference-rx/wiki/RXクラウドソリューション一覧#remote-firmware-update-via-ota"
    click J "https://www.renesas.com/software-tool/qe-ota-development-assistance-cloud-technical-preview-edition"
    click E "https://www.renesas.com/jp/ja/document/scd/ck-rx65n-sim-activation-creating-trial-account-and-using-dashboard-getting-started-guide-ck-rx65n?r=1471546"
```
# AWS FreeRTOS対応IoT機器開発向け評価キット  
※各デバイス毎に対応するFreeRTOSのバージョンは異なります。  
　最新のRX向けFreeRTOSプログラムは、[Renesas GitHub](https://github.com/renesas/iot-reference-rx)に掲載されます。  
　上記にご利用のデバイス向けFreeRTOSが掲載されていない場合、[こちらの旧GitHubリポジトリ](https://github.com/renesas/amazon-freertos/releases)をご確認ください。

| ボード名 | Wi-Fi | Ether | LTE CAT-M1 | AWS Partner Device Catalog | Getting Start Gude | IoT開発向けスタートアップAPN |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| [CK-RX65N v1](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/ck-rx65n-cloud-kit-based-rx65n-mcu-group) | - | 対応 | 対応 | [Link](https://devices.amazonaws.com/detail/a3G8a00000Et8xUEAR/Renesas-CK-RX65N) | [Link](https://www.renesas.com/document/qsg/rx65n-connecting-aws-cloud-freertos-getting-started-guide-ck-rx65n) | [Link](https://www.renesas.com/document/qsg/ck-rx65n-sim-activation-creating-trial-account-and-using-dashboard-getting-started-guide-ck-rx65n) |
| [CK-RX65N v2](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/ck-rx65n-cloud-kit-based-rx65n-mcu-group)（※1） | 対応 | 対応 | - | - | - | [Link](https://www.renesas.com/document/qsg/aws-cloud-connectivity-ck-rx65n-v2-wi-fi-da16600-getting-started-guide) |
| [RX65N CloudKit](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx65n-cloud-kit-renesas-rx65n-cloud-kit) | 対応 | - | - | [Link](https://devices.amazonaws.com/detail/a3G0h000000P0lFEAS/RX65N-Cloud-Kit) |  [Link](https://www.renesas.com/document/qsg/connecting-aws-cloud-freertos-getting-started-guide-renesas-rx65n-cloud-kit-rev100) | <- |
| [Renesas Starter Kit+ for RX65N-2MB](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx65n-2mb-starter-kit-plus-renesas-starter-kit-rx65n-2mb) | - | 対応 | - | [Link](https://devices.amazonaws.com/detail/a3G0L00000AAOkeUAH/Renesas-Starter-Kit-for-RX65N-2MB) |  [Link](https://www.renesas.com/document/qsg/connecting-aws-cloud-freertos-getting-started-guide-renesas-starter-kit-rx65n-2mb-rev100) | <- |
| [RX72N Envision Kit](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx72n-envision-kit-rx72n-envision-kit) | 対応(※2) | - | - | [Link](https://devices.amazonaws.com/detail/a3G0h00000E1zpfEAB/RX72N-Envision-Kit) |  [Link](https://www.renesas.com/document/qsg/connecting-aws-cloud-freertos-getting-started-guide-renesas-rx72n-envision-kit-rev100) | <- |
| [Renesas Starter Kit+ for RX671](https://www.renesas.com/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx671-starter-kit-plus-renesas-starter-kit-rx671) | 対応(※2) | - | - | [Link](https://devices.amazonaws.com/detail/a3G0h00000E20zqEAB/Renesas-Starter-Kit-for-RX671) |  [Link](https://www.renesas.com/document/qsg/getting-started-renesas-starter-kit-rx671) | <- |

※1：CK-RX65N v1、v2の仕様差分は[コチラ](https://github.com/renesas/iot-reference-rx/wiki/CK%E2%80%90RX65N_Specification)をご確認ください  
※2：別売りの[Wi-Fi Pmod拡張ボード](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/ra-cortex-m-mcus/wi-fi-pmod-expansion-board-80211bgn-24g-wi-fi-pmod-expansion-board)が必要です

# チュートリアル
1. [デバイスをAWS-IoTに登録する](https://github.com/renesas/iot-reference-rx/wiki/デバイスをAWS-IoTに登録する)
1. [FreeRTOSプロジェクトの入手](https://github.com/renesas/iot-reference-rx/wiki/FreeRTOSプロジェクトの新規作成・インポート)  
 [FreeRTOSプロジェクトをインポートする(zip)](https://github.com/renesas/iot-reference-rx/wiki/FreeRTOSプロジェクトの新規作成・インポート#freertosプロジェクトのインポート)  
 [FreeRTOSプロジェクトをe2studioで新規作成する](https://github.com/renesas/iot-reference-rx/wiki/FreeRTOSプロジェクトの新規作成・インポート#freertosプロジェクトの新規作成) 
1. [FreeRTOSプロジェクトでAWS IoT Coreへの接続に必要な設定を行う](https://github.com/renesas/iot-reference-rx/wiki/FreeRTOSプロジェクトでAWS-IoT-Coreへの接続に必要な設定) 
1. [Amazon FreeRTOSを実行し、RXデバイスをAWS IoTに接続する](https://github.com/renesas/iot-reference-rx/wiki/FreeRTOSプログラムを実行し、AWS-IoTに接続する)

# トラブルシューティング
* https://www.renesas.com/document/apn/troubleshooting-when-using-amazon-web-services

# FreeRTOS 関連外部リンク集
1. [Amazon FreeRTOS](https://aws.amazon.com/freertos/)
1. [Amazon FreeRTOS の使用開始](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-getting-started.html)
1. [Amazon FreeRTOS ドキュメント](https://docs.aws.amazon.com/freertos/)
	1. [Amazon FreeRTOS ユーザーガイド](https://docs.aws.amazon.com/freertos/latest/userguide/index.html)
	1. [Amazon FreeRTOS API リファレンス](https://docs.aws.amazon.com/freertos/latest/lib-ref/index.html)
	1. [FreeRTOS カーネルの基礎](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/dev-guide-freertos-kernel.html)
# リアルタイムOS解説動画
1. [RTOSチュートリアル（1/7）：なぜRTOSは必要なのか](https://www.youtube.com/watch?v=1emOuolz4ZA)
2. [RTOSチュートリアル（2/7）：タスク](https://www.youtube.com/watch?v=GIw7vFGxAb4)
3. [RTOSチュートリアル（3/7）：ハンドラ](https://www.youtube.com/watch?v=FuYVv410cvo&t=788s)
4. [RTOSチュートリアル（4/7）：システムコール その1](https://www.youtube.com/watch?v=9DlphuPJmv8&t=40s)
5. [RTOSチュートリアル（5/7）：システムコール その2](https://www.youtube.com/watch?v=G9IiFfhLxG4&t=10s)
6. [RTOSチュートリアル（6/7）：構造と性能](https://www.youtube.com/watch?v=Xo4kfilMs_g)
7. [RTOSチュートリアル（7/7）：マルチコアとRTOS](https://www.youtube.com/watch?v=DBa25wjrVoo)

# 旧リポジトリ情報
RX向けFreeRTOSプロジェクトv202107.00-rx-1.0.1以前の情報は、以下GitHubに掲載しています。  
[Renesas amazon-freertos GitHub](https://github.com/renesas/amazon-freertos)