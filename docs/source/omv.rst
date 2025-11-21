.. note::

    こんにちは、Facebook の SunFounder Raspberry Pi & Arduino & ESP32 愛好家コミュニティへようこそ！Raspberry Pi、Arduino、ESP32 の世界を、同じ志を持つ仲間たちと一緒により深く楽しみましょう。

    **参加する理由**

    - **専門サポート**：コミュニティやサポートチームによるアフターサービスや技術的な問題解決を受けられます。
    - **学びと共有**：スキル向上につながるヒントやチュートリアルを交換できます。
    - **先行プレビュー**：新製品発表やスニークピークにいち早くアクセスできます。
    - **特別割引**：最新製品を対象とした限定割引をお楽しみいただけます。
    - **キャンペーンとプレゼント企画**：プレゼント企画やシーズンイベントに参加できます。

    👉 一緒に探索し、モノづくりを楽しみませんか？[|link_sf_facebook|] をクリックして今すぐ参加！


OpenMediaVault の設定
=====================================

.. warning::

   OpenMediaVault は **Raspberry Pi OS のデスクトップ版には対応していません** 。

   正しいオペレーティングシステムがインストールされ、ネットワークが設定されていることを確認してください。  
   ここで説明する手順は :ref:`install_os_sd_rpi` と同じですが、イメージ選択時には Raspberry Pi OS（other）から **Raspberry Pi OS Lite** を選択してください。

   .. image:: img/omv/omv-install-1.png

OpenMediaVault（略して OMV）は、Debian Linux をベースにしたオープンソースの NAS（Network Attached Storage）向けオペレーティングシステムで、家庭および小規模オフィス環境向けに設計されており、ストレージ管理を簡素化しつつ、多様なネットワークサービスを提供します。

以下の手順に従って、Raspberry Pi に OpenMediaVault をインストールしてください。

1. SSH を使って Raspberry Pi に接続する
---------------------------------------------------------------

   ターミナルで次のコマンドを入力します：

   .. code-block:: bash

      ssh pi@raspberrypi.local

   Windows を使用している場合は、PuTTY などの SSH クライアントを使用して Raspberry Pi に接続してください。

2. OpenMediaVault をインストールする
------------------------------------------

   ターミナルで次のコマンドを入力します：

   .. code-block:: bash

      wget https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install  
      chmod +x install  
      sudo ./install -n

   これにより、OpenMediaVault 用のインストールスクリプトがダウンロードされ実行されます。  
   インストール後は、Raspberry Pi を再起動しないでください。

3. OpenMediaVault にアクセスする
--------------------------------------

   ブラウザで次の URL を入力して OpenMediaVault にアクセスします：

   .. code-block:: bash

      http://raspberrypi.local

   .. note:: 上記 URL にアクセスできない場合は、代わりに IP アドレス（例： http://192.168.1.100 ）を使用してください。

   ログインページが表示されたら、デフォルトのユーザー名とパスワードでログインします。 デフォルトのユーザー名は ``admin``、パスワードは ``openmediavault`` です。

   .. image:: img/omv/omv-login.png

   ログイン後、OpenMediaVault のメイン画面が表示されます。

   .. image:: img/omv/omv-main.png

   これで OpenMediaVault のインストールとアクセスが完了しました。続いてストレージの設定を行っていきます。



4. RAID を設定する（オプション）
---------------------------------------

   NVMe RAID は、複数の NVMe SSD を RAID 技術で構成するストレージソリューションで、NVMe プロトコルの高速性と RAID による冗長性・性能向上を同時に活用できます。 一般的な RAID レベルには RAID 0、1、5、10 などがありますが、NVMe SSD が 2 台の場合は主に RAID 0 と RAID 1 を使用します。

   * RAID 0 はストライピング方式で、データを複数のストライプに分割し、複数のドライブに分散して保存することで読み書き速度を向上させます。冗長性はなく、いずれか 1 台のドライブが故障すると全データが失われます。
   
   * RAID 1 はミラーリング方式で、同じデータを複数のドライブへ複製して保存し、冗長性を確保します。読み書き速度は基本的に単一ドライブの性能に依存しますが、いずれかのドライブが故障しても、残りのドライブからデータを利用できます。

   .. note:: RAID 0 または RAID 1 を構成するには、少なくとも 2 台のディスクが必要です。RAID 0 の場合、RAID ボリュームの容量はすべてのディスク容量の合計になり、RAID 1 の場合は最も小さいディスクの容量と同じになります。

   1. ``System`` メニューから ``Plugins`` をクリックし、 ``openmediavault-md`` プラグインを検索してインストールします。


   .. image:: img/omv/omv-raid-1.png

   2. ``Storage`` メニューの ``Disks`` をクリックし、2 台の SSD を消去します。

   .. image:: img/omv/omv-raid-2.png

   3. この操作はディスク上のデータをすべて消去します。重要なデータは必ず事前にバックアップを取ってください。

   .. image:: img/omv/omv-raid-3.png

   4. 消去モードは ``QUICK`` を選択すれば十分です。

   .. image:: img/omv/omv-raid-4.png

   5. ``Multiple Device`` タブを開き、 ``Create`` をクリックします。

   .. image:: img/omv/omv-raid-5.png

   6. Level で Stripe（RAID 0）または Mirror（RAID 1）を選択します。Devices で先ほど消去したディスクを選択し、 ``Save`` をクリックして RAID の作成を開始します。

   .. image:: img/omv/omv-raid-6.png

   .. note:: RAID 設定時に「500 - Internal Server Error」が表示される場合は、OMV システムの再起動を試してください。

   7. ``Apply`` ボタンをクリックして設定を反映します。

   .. image:: img/omv/omv-raid-7.png

   8. RAID の状態が ``100%`` になるまで待ちます。

   .. image:: img/omv/omv-raid-8.png


5. ストレージを設定する
--------------------------

   OpenMediaVault のメイン画面で、左側メニューから ``Storage`` をクリックし、 ``Disks`` タブを開きます。  
   ここに Raspberry Pi に接続されているすべてのディスクが表示されます。NVMe PIP に接続したドライブが認識されていることを確認します。

   .. image:: img/omv/omv-disk.png

   1. サイドバーで ``File System`` を選択し、新しいファイルシステムを作成してマウントします。ファイルシステムの種類には ``ext4`` を選択してください。

   .. image:: img/omv/omv-mount.png

   2. Device を選択し、保存します。
   
   .. note:: RAID を構成した場合、デバイス一覧に RAID デバイスが表示されます。それを選択して保存してください。

   .. image:: img/omv/omv-mount-2.png

   3. ファイルシステムを作成中であることを示すウィンドウが表示されるので、処理が完了するまでしばらく待ちます。

   .. image:: img/omv/omv-mount-3.png

   4. 完了後、 ``Mount`` 画面に移動し、作成したファイルシステムを選択して Raspberry Pi にマウントします。

   .. image:: img/omv/omv-mount-4.png

   .. note:: ディスクが 2 台ある場合は、同じ手順を繰り返して 2 台目のドライブもマウントできます。

   5. マウント後、``Apply`` をクリックして設定を反映します。ファイルシステム一覧にハードドライブ上の領域が表示されていれば成功です。

   .. image:: img/omv/omv-mount-5.png

   これで OpenMediaVault 上でストレージが正しく構成され、ハードドライブがマウントされました。以降は OpenMediaVault からストレージ管理を行えます。


6. 共有フォルダを作成する
---------------------------------------

   1. ``Storage`` ページで ``Shared Folders`` タブを開き、 ``Create`` をクリックします。

   .. image:: img/omv/omv-share-1.png

   2. ``Create Shared Folder`` ページで、共有フォルダ名、使用するドライブ、フォルダパス、アクセス権を設定し、 ``Save`` をクリックします。

   .. image:: img/omv/omv-share-2.png

   3. 作成された共有フォルダが一覧に表示されます。内容を確認し、問題なければ ``Apply`` をクリックして反映します。

   .. image:: img/omv/omv-share-3.png

   これで共有フォルダの作成が完了しました。


7. 新しいユーザーを作成する
---------------------------------------

   共有フォルダへアクセスするために、新しいユーザーアカウントを作成します。以下の手順に従ってください。

   1. ``User`` ページで ``Create`` をクリックします。

   .. image:: img/omv/omv-user-1.png

   2. ``Create User`` ページで新しいユーザー名とパスワードを入力し、 ``Save`` をクリックします。

   .. image:: img/omv/omv-user-2.png

   これで新しいユーザーが作成されました。


8. 新しいユーザーに権限を設定する
---------------------------------------

   1. ``Shared Folders`` ページで、先ほど作成した共有フォルダを選択し、 ``Permissions`` ボタンをクリックします。

   .. image:: img/omv/omv-user-3.png

   2. ``Permissions`` ページで、ユーザーやグループに対するアクセス権を設定し、 ``Save`` をクリックします。

   .. image:: img/omv/omv-user-4.png

   3. 設定後、 ``Apply`` をクリックして反映します。

   .. image:: img/omv/omv-user-5.png

   これで新しいユーザーを使って共有フォルダへアクセスできるようになります。


9. SMB サービスを設定する
---------------------------------------

   1. ``Services`` ページで ``SMB/CIFS`` → ``Setting`` タブを開き、 ``Enable`` にチェックを入れて ``Save`` をクリックします。

   .. image:: img/omv/omv-smb-1.png

   2. ``Apply`` をクリックして設定を反映します。

   .. image:: img/omv/omv-smb-2.png

   3. ``Shares`` ページに移動し、 ``Create`` をクリックします。

   .. image:: img/omv/omv-smb-3.png

   4. ``Create Share`` ページで、共有フォルダのパスを選択し、 ``Save`` をクリックします。このページには他にも多くのオプションがあるので、必要に応じて設定してください。

   .. image:: img/omv/omv-smb-4.png

   5. ``Apply`` をクリックします。

   .. image:: img/omv/omv-smb-5.png

   これで SMB サービスの設定は完了です。SMB プロトコルを通じて共有フォルダへアクセスできるようになりました。


10. Windows から共有フォルダにアクセスする
--------------------------------------------

   1. ``This PC`` （エクスプローラー）を開き、 ``Map network drive`` （ネットワークドライブの割り当て）をクリックします。

   .. image:: img/omv/omv-network-location-1.png

   2. 表示されたダイアログの ``Folder`` 欄に Raspberry Pi の IP アドレス（例： ``\\192.168.1.100\`` ） もしくはホスト名（例： ``\\pi.local\`` ）を入力します。

   .. image:: img/omv/omv-network-location-2.png

   3. ``Browse`` ボタンをクリックし、アクセスしたい共有フォルダを選択します。このとき、先ほど作成したユーザー名とパスワードの入力が求められます。

   .. image:: img/omv/omv-network-location-3.png

   4. 「Reconnect at sign-in（サインイン時に再接続）」にチェックを入れ、 ``Finish`` をクリックします。

   .. image:: img/omv/omv-network-location-4.png
   
   5. これで NAS 上の共有フォルダにアクセスできるようになります。

   .. image:: img/omv/omv-network-location-5.png

10. Mac から共有フォルダにアクセスする
---------------------------------------

   1. Finder の ``Go`` メニューから ``Connect to Server`` をクリックします。

   .. image:: img/omv/omv-mac-1.png

   2. 表示されたダイアログで、Raspberry Pi の IP アドレス（例： ``smb://192.168.1.100`` ） またはホスト名（例： ``smb://pi.local`` ）を入力します。

   .. image:: img/omv/omv-mac-2.png

   3. ``Connect`` ボタンをクリックします。

   .. image:: img/omv/omv-mac-3.png

   4. 表示されたダイアログで、先ほど作成したユーザー名とパスワードを入力し、再度 ``Connect`` をクリックします。

   .. image:: img/omv/omv-mac-4.png

   5. これで NAS 上の共有フォルダにアクセスできるようになります。

   .. image:: img/omv/omv-mac-5.png
