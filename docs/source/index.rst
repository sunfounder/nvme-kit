.. note::

    こんにちは、Facebook の SunFounder Raspberry Pi & Arduino & ESP32 愛好家コミュニティへようこそ！Raspberry Pi、Arduino、ESP32 の世界を、同じ志を持つ仲間たちと一緒により深く楽しみましょう。

    **参加する理由は？**

    - **専門サポート** ：コミュニティとサポートチームによるアフターサービスや技術的な問題解決が受けられます。
    - **学ぶ＆共有する** ：スキル向上につながるヒントやチュートリアルを共有できます。
    - **先行プレビュー** ：新製品発表や先行プレビューをいち早くチェックできます。
    - **特別割引** ：最新製品を対象とした特別割引をお楽しみいただけます。
    - **季節イベント＆プレゼント企画** ：キャンペーンやプレゼント企画に参加できます。

    👉 一緒に学び、創造を楽しむ準備はできましたか？[|link_sf_facebook|] をクリックして今すぐ参加しましょう！


.. _identify_model:

SunFounder NVMe キットシリーズ
=====================================

NVMe Kit シリーズは、Raspberry Pi を使用して NVMe SSD の読み書きを行うためのハードウェアキットです。Raspberry Pi 5 に対応しています。

キットは 2 種類あり、1 つは **Dual NVMe Raft**、もう 1 つは **General NVMe PIP** です。両者の違いは、 **Dual NVMe Raft** は 2 基の NVMe SSD スロットを備えており、 **General NVMe PIP** は 1 基のみの NVMe SSD スロットを搭載している点です。

.. note:: Dual NVMe Raft および General NVMe PIP を使用する際は、Raspberry Pi 5 の公式 27W 電源アダプターのご利用を推奨します。安定した電力供給を確保するためです。非公式・低出力・規格外の電源を使用すると、SSD が正常に動作しない可能性があります。

.. warning:: NVMe SSD のホットプラグは絶対に行わないでください。デバイス故障の原因となる場合があります。

このドキュメントを読み進めることで、それぞれの使い方を詳しく確認できます。



.. toctree::
   :maxdepth: 2
   :caption: Home Page

   About NVME Kit <self>

.. toctree::
   :maxdepth: 2
   :caption: Installation & Setup

   install/install_raspberry_os.rst
   omv

.. toctree::
   :maxdepth: 2
   :caption: Hardware & Compatibility

   dual_nvme_raft
   nvme_pip
   compatible_nvme_ssd.rst

.. toctree::
   :maxdepth: 2
   :caption: Troubleshooting & FAQ

   faq


**Copyright Notice**

本マニュアルに含まれるテキスト・画像・コードなどすべての内容は SunFounder 社に帰属します。これらは関連する法令や著作権規定の範囲内で、個人的な学習・調査・鑑賞・その他の非営利目的でのみ使用できます。著者および権利者の合法的権利を侵害しないようご注意ください。許可なく商用利用を行った個人または団体に対しては、当社は法的措置を講じる権利を保有します。



