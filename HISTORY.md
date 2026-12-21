### 0.1.65.0

- LaunchPadダイアログのリサイズ時に、ページ内のコントロールがサイズ変更に追従しない不具合を修正。

### 0.1.64.0

- 管理者モードで実行時、Volume File Explorerウィンドウのファイルリストで、システムボリュームのルート直下にある $Extend ディレクトリが正しく表示されない不具合を修正。

### 0.1.63.0

- Volume File Explorerウィンドウを開くメインメニューまたはコンテキストメニューの従来の項目テキストを\[Display Contained Files\]に変更。

- 他ウィンドウ経由ではなく、Volume File Explorerウィンドウを直接開くメニュー項目を新規に追加。
  - メニューの\[File\]>\[Miscellaneous\]から\[Volume File Explorer\]を選択します。

- Build62で追加したFile Timestamp Browserウィンドウを単独のウィンドウから、Volume File Explorerウィンドウ内でビューを切り替える仕様に変更。
  - Volume File Explorerの右上にあるメニューボタンから\[DateTime Browser\]を選択して切り替えます。ファイルリストに戻す場合は\[File List\]を選択します。


### 0.1.62.0

- File Timestamp Browserウィンドウを追加（暫定）。   
NTFSボリュームで、ボリュームデータにアクセス出来る場合（一般的にAdministratorモード下で実行）のみ全ての情報が
表示可能です。MFTのレコードから$FILE_NAME属性の日時データを読み取り表示します。

- Tool Padに\[Indirect String\]ページを追加。   
入力文字列を SHLoadIndirectString API に渡して、その出力を表示します。文字列リソースを持つファイル（PEファイルなど）や
PRIファイル、またはパッケージ名から文字列リソースを取り出して確認したい場合に使用します。

- その他不具合修正。

### 0.1.61.0

- Volume File Explorerウィンドウに、NTFSボリューム上のファイルのレコード名を表示する "NTFS Record Information"ダイアログを追加。   
  - Volume File Explorer上でファイルまたはディレクトリを選択し、コンテキストメニューを開いて [Inspact File]>[NTFS Record Information]を選びます。
  - レコードをダブルクリックするとレコードのダンプウィンドウが開きます。
  - 基本的には管理者モードで使用できます。

- Sector/Cluster Dumpウィンドウ、Gotoダイアログの16進数文字入力フィルタを廃止。
  16進数用"0x"が自由に入力できない、Ctrl+Vでクリップボードからテキストをペーストができないといった不都合回避の為。

- Volume File Explorerウィンドウ、Root Directories表示中にGotoダイアログを開くとアプリケーションが終了する不具合を修正。

- Tools Padウィンドウの Date Timeページ、[NOW]ボタン押下時の処理を実装。

### 0.1.60.0

- Volume File Exploer,Gotoダイアログを更新。
  - 入力パスに環境変数が含まれる場合、変数の値を展開する様にした。
  - 移動先をFileID(FRN)で指定できる様にした。"::0xXXXX" の形式で記述。
  - 入力パスをNT Object Namespace形式と解釈するチェックボックスを追加。

- Volume File Exploer,Searchのパラメータに以下のオプションを追加。
  - タイムスタンプの検索条件に曜日を追加。
  - リパースポイントを処理しないオプションを追加。

- Tool Padウィンドウを追加。

### 0.1.59.0

- LaunchPadを追加。   
メニューの File \> Tools \> Launch External Tools   
外部のWindows標準アプリケーションを開きます。

- その他、ミススペリング修正などの調整。

### 0.1.58.0

- Volume File Exploerを開いた状態でVolumeWalker終了した時、次回起動時に参照する為に現在のパスを保存するオプションが有効な場合、32767文字までのパスの保存に対応。   
  これはVolumeWalkerを -weオプション付きで起動した場合に有効になります。   

- Volume File Exploerのツールバーメニューから\[Lookup Stream By LCN\]機能を実行できない不具合を修正。

- Volume File ExploerのGoToダイアログで、ユーザーが ".."を入力てOKボタンを押した場合に、メモリを二重解放していた不具合を修正。加えてダイアログ終了時の処理を整理。

- Volume File ExploerのGoToダイアログでファイルを指定した時、選択されたファイル以外の選択状態が解除されない不具合を修正。

### 0.1.57.0

- Cluster InformationとSteram Informationダイアログを追加。   
  Volume File Explorerウィンドウで項目を選択してコンテキストメニューを開き、以下の場所から開きます。
  [Inspects File] \>   
  &nbsp;&nbsp;&nbsp;&nbsp;[Cluster Information]   
  &nbsp;&nbsp;&nbsp;&nbsp;[Steram Information]

- Volume File Explorerウィンドウ、コンテキストメニューの[Binary Dump]の位置を変更。   
  [Inspects File] \> [Binary Dump]に移動。

- Volume File Explorerウィンドウ、リスト上のファイルが実行可能な場合のアイコンを変更した。

- Volume File Explorerでファイル検索時、Change（属性変更日時）で比較処理が抜けていた不具合を修正。

- Volume File Explorerでファイル検索時、Last Access（最終アクセス日時）の比較時に、誤ってChange日時と比較していた不具合を修正。

- fsfilelib.dll エクスポーズ関数のスペルミス修正。   
  "ReadFileClusterInformaion" ⇒ "ReadFileClusterInformation"

### 0.1.56.0

- Recycle Bin Usageウィンドウを追加。
  - 各ドライブでのごみ箱の内容を表示します。

- volumeinfo.exe のコンテキストメニュー処理方法を変更。

- その他メモリリーク、不具合等の修正。

### 0.1.55.1

- \[Create Disk Image File\],\[Write Back Disk Image File\]が開けない不具合を修正。

### 0.1.55.0

- Volume File ExplorerのSimple Binary Dumpの更新。
  - ファイルを開く際、ファイルに代替ストリームが含まれる場合、ストリームを選択して開ける様にした。
  - ディレクトリに代替ストリームが割り当てられている場合にもストリームを選択して開ける様にした。

- fsfilelib.dllを再構成。エクスポーズされた関数名を変更・整理中。

- volumeinfo.exeのメニューを更新。

- volumeinfo.exeのビューに"Relation View"を追加。

- volumewalker.exe コマンドライン変更。
  - /nx オプションの追加。
  - /nオプション指定時に/weを打ち消し

- libmisc,libntwdkのソースコード整理。

### 0.1.54.0

-  **【重要】** 今後の開発の機能区分、構成を考慮して、DLL名を変更しました。
   - fsvolumelist.dll -> fsvolumedisks.dll
   - fsvolumefilelist.dll -> fsvolumefiles.dll   
旧版ビルドを展開したディレクトリに、新しいビルドを上書きコピーする際注意してください。旧DLLは削除する事をお奨めします。

- Releases で提供する書庫ファイル名、書庫内のディレクトリ名を変更しました。

- ソースコードの変更は上記名称変更に関係する箇所のみで、機能追加・不具合修正に関するものはありません。

### 0.1.53.0

- Create Image File と Write Back Disk Image File 機能を追加。   <br><br>
**これらの機能の使用は非推奨です。比較的小容量の外部USBメモリなどの実験用に実装されています。**    <br><br>
メニューの \[File\]\>\[Tools\]\>\[Deprecated Features\] から選択します。   
Create Image Fileは、ディスクまたはボリュームのセクタまたはクラスタデータを単純にファイルに書き出します。   
Write Back Disk Image Fileは、そのファイルをそのまま指定されたディスクまたはボリュームに書き込みます。<br>   
**警告**  
イメージファイルはメタ情報などが付加されない生のままのセクタ/クラスタのデータです。**それらをディスクまたはボリュームに書き戻す際、一切の検証が行われない事に注意してください。誤って書き込みをするとディスクを破壊してデータが失われたりシステムを起動できなくなります。**

- ToolsメニューにRun file dialogを追加。   
メニューの \[File\]\>\[Tools\]\>\[Run file dialog\] を選択します。   
WindowsのExplorerが使用している（従来の）「ファイル名を指定して実行」と同等のダイアログを表示します。

- Volume File Explorerからファイルのドラッグを可能にした（試験的な機能の有効化）。

### 0.1.52.0

- Dos　Drives ウィンドウのコンテキストメニューに "Action" 項目（サブメニュー）を追加。   
サブメニュー下に、次のコマンドを追加しました。Volumesウィンドウに存在するものと同じです。

    - \[Edit Volume Label\] ドライブのボリュームラベルの編集
    - \[Edit Volume Object Id\] ドライブのボリュームObjectIDの編集
    - \[Mount to Folder\] フォルダへドライブをマウント
    - \[Lookup Stream Name by LCN\] LCNからストリーム名をドライブ上で調べる

- Volume File Explore ウィンドウから、簡易バイナリビューアーダイアログを開くコマンドを追加。   
リスト上の項目を選択してコンテキストメニュー開き、\[Simple Binary Dump\]を選択します。

- Win32のリストビューコントロールを使用している場所で、フォーカスを持つ選択項目行の左端がリストビューのウィンドウ外に出ている時、メニューキー（またはShift+F10）を押してコンテキストメニューを表示すると正しい位置に表示されない不具合を修正。
フォーカスを持つ選択項目行が完全にウィンドウ外にある場合、コンテキストメニューは表示しない様にした。

- Volume Drive Relation View ウィンドウのWin32 ツリーコントロールで、選択された項目の矩形がツリービューのウィンドウの外に出ている、または矩形の一部のがウィンドウの外に出ている時、メニューキー（またはShift+F10）を押してコンテキストメニューを表示すると正しい位置に表示されない不具合を修正。
選択された項目の矩形が完全にウィンドウ外にある場合、コンテキストメニューは表示しない様にした。

- Volume File Explorer ウィンドウで、ファイルやディレクトリのサイズが0の場合の\[Size\]列と\[Allocation Size\]列の表示を変更。

### 0.1.51.0

- ソースコードの整理・更新。

### 0.1.50.0

- ウィンドウの名称を変更。   
"Volume Files Browser" を "Volume File Explorer"に変更。

- 一部のメニュー文言を見直し。   
  ex) "Open Location" ->  "Open in Shell"

- Volume Listウィンドウに\[Mount to Folder\]コマンドを追加。

- Disk Drive Informationウィンドウの"Physical Disk Size"項目にサイズを16進数でも表示する様に変更。

- 仕様見直しの為、Volume File Explorerウィンドウの \[Cluster Information\]と\[Stream Information\]コマンドを無効化。

### 0.1.49.0

- Volume Informationウィンドウに"Size Detail Information"グループを追加。   
`fsutil volume diskFree <Volume>` と同等の情報を表示します。

### 0.1.48.0

- VolumeInfo.exe のツリーに項目を追加。   
     - Volume Mount Point   
     - Encryption Volumes   
     - VDS Console   

- Volume Informationウィンドウに"NTFS Extended Volume Data"グループを追加。

- ソースコードの整理・更新。

### 0.1.47.0

- Volume InformationウィンドウにPersistent Volume Stateグループを追加。   
  PERSISTENT_VOLUME_STATE_* フラグを表示します。

### 0.1.46.0

- Scratch Padウィンドウの表示を改善（フォントの設定方法を変更）。

- Volume Files BrowserウィンドウのPhysical Offset関係の処理を調整。

### 0.1.45.0

- VDS Consoleウィンドウを追加。

- Scratch Padウィンドウを追加。

- Physical Drivesウィンドウを表示中は各ドライブをオープンしたままだった仕様を、初期表示時や更新時の情報収集後はクローズする様に変更した。

- Volume Files Browserウィンドウで、NTFS以外のファイルシステムで[Cluster Information]を実行すると「パラメータが間違っています」とエラーが表示される不具合を修正。

- Volume Files Browserウィンドウで、クラスタ、物理ドライブ、物理ドライブオフセットの表示を改善。

- Simple Hex Dumpウィンドウのヘッダ表示を変更。

- その他ソースコード、ライブラリ整理・更新。

### 0.1.44.0

- Volume Files Browserウィンドウのソース構成、ビルド環境を更新。   
開発実験版と同じ基盤の構成に移行しました。

- Volume Files BrowserウィンドウのCluster Informationで、ミラーボリューム上のファイルの情報を正しく表示できない不具合を修正。

- libmiscライブラリの更新。

### 0.1.43.1

- volumeinfo.exeで項目選択ペインから物理ドライブを選択した時、物理ドライブ情報ページが更新されない不具合を修正。   
本修正に関連したモジュールのみ0.1.43.1に更新されています。

### 0.1.43.0

- Volume Files Browserウィンドウに\[Lookup Stream By LCN\]コマンドを公開。      
このコマンドは管理者モードで実行時のみ使用できます。   
ツールバーのメニューボタンから選択してください。

- ソースコードの整理。

### 0.1.42.0

- Volume Files Browserウィンドウに\[Stream Information\]コマンドを追加。      
代替ストリームを持つファイル,ディレクトリの場合、名前とサイズを表示します。   
ファイル項目を選択し、コンテキストメニューを開いて選択してください。

- ソースコードの整理。

### 0.1.41.0

- Volume Files Browserウィンドウに\[Cluster Information\]コマンドを追加。   
ボリューム上のクラスタ配置情報を表示します。

- Volume Files Browserウィンドウでファイル検索時のパラメータに\[Alternate Stream\]を追加。

- Sector/Cluster Dumpウィンドウで他のウィンドウから表示更新要求を受け取った時にメモリリークを起こす不具合を修正。

### 0.1.40.0

- Volume Files Browserウィンドウでアクセス不可のボリューム（アクセス権が無い、メディアの準備ができていない、認識できないボリュームなど）をエラーで表示した後、別のアクセス可能なボリュームを参照すると、ツールバーのメニューボタンが無効のままになる不具合を修正。

- Volume Files Browserウィンドウに"GoTo Directory"コマンドを追加。

- Volume Files Browserウィンドウのツールバーで、フォルダアイコンボタンの機能を\[Traverse in Volume\] から \[GoTo Directory\]に変更。

- 上記に伴いVolume Files Browserウィンドウのショートカットキーの挙動を整理。   
  |Key  |Command  |
  |---|---|
  |Ctrl+G|Goto Directory|
  |Ctrl+Shift+G|Traverse in Volume|

- Volume Files Browserウィンドウで、ディレクトリを読み取れずエラー表示になる時にビープ音の鳴動を廃止。

### 0.1.39.0

- Volume Mount Pointウィンドウ,Minifilter Driverウィンドウを開くと空白のウィンドウが表示される不具合を修正。

### 0.1.38.0

- Storade Devicesウィンドウに \[Export All Items\] コマンドを追加。

- Volume Drive Relation Viewウィンドウのツリーをテーマ適用表示に変更。

- ソースコード、ライブラリの整理・更新。

### 0.1.37.0

- Volume Informationウィンドウのグループ名スペルミス修正 "Physcial Drives" -> "Physical Drives"。

- ソースコード内、定数のスペルミス修正 "COSTRY" -> "COSTLY"。

- "View Files in Volume"を "Volume Files Browser"に名称変更。

- Volume Files Browserウィンドウで、RootDirectories表示を有効化。

### 0.1.36.0

- Volume FilesウィンドウでMirrorボリューム上のファイルを参照した時、\[Physical Drive\],\[Physical Offset\]が表示されない不具合を修正。   
この場合、最初に検出した物理ドライブとオフセットが表示されます。

### 0.1.35.0

- Volume ListウィンドウにAssign Drive/Remove Driveコマンドを追加。   
管理者モードで実行中の場合にコマンドは成功します。   
コンテキストメニューを開き、\[Action\]\>\[Add Drive\] または \[Remove Drive\]を選択します。

- Volume Filesウィンドウの挙動をシングルトン（ウィンドウをひとつだけ開く）に変更。

- Volume Filesウィンドウでファイルにも簡易アイコンを表示。

- Volume Filesウィンドウを閉じる際にイメージリストがリソースリークしていた不具合を修正。

- Disk Drive InformationウィンドウでMBRディスクを表示した時、LDMパーティションの種類が誤って表示される不具合を修正。

- fsvolumehelp.dll GetDiskExtents() でメモリリークが起きることがある不具合を修正。

- fsvolumelist.dll CDiskFindVolume::GetVolumeDiskExtents() でメモリリークが起きることがある不具合を修正。

- Volume Filesウィンドウ Traverse DialogでAutoCompleteの補完プルダウンリストを開いた場合、ダイアログを閉じる時にIAutoComplete2::Releseを呼び出しても参照カウントが0にならず、オブジェクトの解放ができていない不具合の回避策を入れた。

- その他、ソースコード,ライブラリの整理。

### 0.1.34.0

- ソースコードの整理。

### 0.1.33.0

- Volume Filesウィンドウの更新。

- ソースコードの整理。

### 0.1.32.0

- Search Result ウィンドウを追加。   
Volume Filesウィンドウでディレクトリを選択してコンテキストメニューを開き\[Search\]を選択します。   
この機能が最終的に実装されるかどうかは未定です。

- ソースコードの整理,他のプロジェクトで使用しているライブラリの同期。

### 0.1.31.0

- ソースコードの整理,機能追加準備及び他プロジェクトとの同期。

### 0.1.30.0

- Volumesウィンドウに以下のコマンドを追加。   
  - Edit Volume Label   
ボリュームラベルを編集します。
  - Edit Object Id   
ボリュームのオブジェクトIDを編集します。ボリュームIDではありません。また編集はお勧めできません。
  - Lookup Stream Name By LCN   
ファイルのLCNからボリューム上のストリーム名を検索します。

  項目を選択して右クリックで表示されるメニューの\[Action\]から選択します。   
  通常は管理者モード下でコマンドを実行できます。

- Volume Drive Relation Viewウィンドウを追加。

- BitLocker ウィンドウを追加。

### 0.1.29.0

- Volume Mount Point ウィンドウを追加。   
各ボリュームのマウントポイント一覧を表示します。通常、管理者モードで実行した場合のみ情報を表示できます。

- ソースコードの整理。

### 0.1.28.0

- Volume Information,Physical Drive Information,Drive Layoutで更新(Refreshコマンド)できない不具合を修正。

- ソースコードの整理・同期、不具合修正。

- fsvolumehelp.dllのヒープメモリ使用方法の見直し。

### 0.1.27.0

- Volume Filesウィンドウで検索ダイアログが開かない不具合を修正。

- Aboutダイアログに表示される情報を"Windows Version"から"System Information"に整理・変更。

- その他、ソースコードの整理。

### 0.1.26.0

- Disk Performance ウィンドウを試験的に追加。   
Volumes,MS-DOS DrivesまたはPhysical Drivesウィンドウからボリュームまたはドライブを選択して開きます。   
IOCTL_DISK_PERFORMANCE I/Oコントロールで得られた値をそのまま表示します。

### 0.1.25.0

- ボリューム内のファイルを参照するウィンドウを追加。

### 0.1.24.0

- ビルド環境、ソースコードの整理。

### 0.1.23.0

- ビルド環境、ソースコードの整理。

- Aboutダイアログのシステム情報の表示順を調整。

### 0.1.22.0

- サブツールとして Volumeinfo.exe を公開ビルドに組み込み。   
VolumeWalkerウィンドウの一部をSDI Frameに組み込んだ簡易版です。
VolumeWalker本体と異なりシステムでダークモードを設定した場合、メインウィンドウのみダークモード表示されます（ダイアログボックスは除く）。

- その他軽微な不具合修正。

### 0.1.21.0

- ビルド環境整理。   

- メニュー項目並びの調整。

### 0.1.20.0

- ビルド環境整理のみ。   
  フォルダの名称変更 fsvoumewalker/ ⇒ volumewalker/    
  機能の追加、変更等はありません。

### 0.1.19.0

- 実行ファイルの名称を変更。   
 fsvoumewalker.exe ⇒ volumewalker.exe

- Volume Contents Browserの仕様を全面見直しの為機能を一旦削除。プロジェクトからも削除。   
  0.1.8.0以来含まれていたfsvolumecontents.dllは削除されました。

### 0.1.18.0

- Volume Informationにボリューム使用量バー表示の表示不具合を修正。

- Volume Contents Browser - Filesウィンドウの仕様を変更するために一部機能を制限・再構成。   
ComboBoxは無効化されました。

- 他プロジェクトと同期の為にソース・ライブラリ整理。

### 0.1.17.0

- Volume Informationにボリューム使用量バー表示行（ Usage% 行 ）を追加。

### 0.1.16.0

- Volume Contents Browser - Filesウィンドウを更新。

- ウィンドウレイアウトを保存して終了後、次回起動時にPhysical Drive Informationの参照していたドライブが存在しないと起動できない不具合を修正。

- ウィンドウレイアウト保存モード時で終了する時、SimpleHexDumpが開いているとヒープ破壊エラーを起こす不具合を修正。

### 0.1.15.0

- FDドライブが存在するPCで実行した時、ディスクが挿入されていない状態でアクセスする際に表示されるエラーメッセージを抑止。

- Volume Listの列に\[Creation Time\]を追加。

- Volume InformationのGeneralグループにDeviceType項目を追加。

- プロセスのプレースホルダー互換性モードを開示に設定。   
Volume Contents Browser - Filesウィンドウの表示に影響します。

- AboutダイアログにWindows Product名とSystem Install Dateを追加。

- 暫定的にWindows Vistaでも実行可能にした。（永続的なものではありません）

- その他、ソース・ライブラリ整理。

### 0.1.14.0

- MS-DOS DrivesウィンドウからOpen Locationを実行するとクラッシュする不具合を修正。

- 32bit版の Volume Contents Browser - Filesウィンドウで C:\を参照できない不具合を修正。

- Volume Contents Browser - Filesウィンドウの [属性]列のソートが、HexまたはBit表示モードの時適切ではない不具合を修正。

- 32bit版でDisk Drive Layoutを開くとアプリケーションエラーで終了する不具合を修正。

- 簡易ダンプウィンドウで、データが読み込みエラーになると、ツールバーのGotoボタンも無効化されて移動ができなくなる不具合を修正。

- 簡易ダンプウィンドウで、バイトデータの0x20(空白)が[Character]列で'.'と表示されている不具合を修正。

- Volume Informationウィンドウの NTFSグループ,Mft2StartLcn項目のラベル綴り誤りを修正（"Mft2StartLcnt"->"Mft2StartLcn"）。

- バージョン情報ダイアログにx64またはx86の表記を追加。

- その他、ソース・ライブラリ整理。

### 0.1.13.0

- Volume Contents Browser - Files ヒストリ機能を実験的に追加。

- Volume Contents Browser - Files カラムローダーのメモリリークを修正。

- Storage Devicesの以下の列タイトルを変更。   
  "Last Arrival Date"-> "Arrival Date"   
  "Last Removal Date"-> "Removal Date"   

- コメント内の誤記"Auther"を"Author"に訂正。

- Physical Drive Information のメモリ（m_pvi）がリークしていた不具合を修正。

### 0.1.12.0

- VolumesとMS-DOS Drivesの\[Usage Rate\]列の名称を\[Usage %\]に変更。

- MS-DOS DrivesからContents Browser - Filesを開く場合、NTデバイス名ではなくドライブ名を使用する様に変更。

- MS-DOS Drivesでボリューム容量が0(CD Audioの様な)の場合、Usage%が誤って表示される不具合を修正。

- VolumesとMS-DOS Drivesに Open Locationコマンドを追加。  
  Explorer,Terminal,PowerShell,Prompt,Bashの選択を用意。

- グループビューが有効のウィンドウ（Volume/Drive Information,Storage Devices,Minifilter Driver)で、グループ項目にフォーカスを置いた時にSpace,Enterキーでグループを開閉できる様にした。

- SimpleHexDumpでCD Audioを読み込んだ時の挙動を修正。

- SimpleHexDumpのツールバーの挙動を整理。

- Contents Browser - Files
  32767文字パス(16383階層)のディレクトリから上のディレクトリに移動した際、誤った位置に移動してしまう不具合を修正。

- Contents Browser - Files
  以下の列にドロップダウンボタンを設けて列の表示内容を変更できる様にした。   
   \[Attributes\]   
   \[Size\]   
   \[Allocation Size\]   
   \[Date\]   
   \[Creation Time\]   
   \[Last Access Time\]   
   \[Change Time\]   

- Contents Browser - Files のGotoコマンドで"."を入力するとタイトルバーにテキストが表示されなくなり、構成保存が有効な場合 iniファイルに不正なパスが保存されて次回起動時にエラーになることがある不具合を修正。

- Contents Browser - Change Journal Viewer のコンテキストメニューが無効化のままだった不具合を修正。

### 0.1.11.0

- Volume Information,Disk Drive Information ウィンドウで、ウィンドウ内テキスト検索をした時に、一致したテキストが含まれる行を降順（または昇順）に正しく選択しない不具合を修正。

- Volume Informationのグループ名 'Generic' を 'General' に変更。

### 0.1.10.0

- ソフトウェアの名称をVolumeWalkerに変更しました。

- Storage Devicesウィンドウに\[Last Arrival Date\]\[Last Removal Date\]列を追加。

- Storage DevicesウィンドウでVolumesグループを追加（従来コメントアウトされていたものを有効化）

- Mounted Deviceの\[identifier\]列のソートが実装されていなかった不具合を修正。

- ウィンドウレイアウトの保存機能を仮実装。   
  オプション -we を付けて起動すると終了時にexeと同じ場所にlayout.iniを作成します。次回-we を付けて起動すると保存したウィンドウレイアウトを読み込みます。

- 引数で言語IDを指定できる様にした（暫定機能）。

### 0.1.9.0

- 全ウィンドウに簡易的なウィンドウ内テキスト単純検索機能を追加。

- Contenrt Browser-Fileを調整・更新。

- Contenrt Browser-Change Jouranlを調整・更新。

### 0.1.8.0

- Volume Contents Browserウィンドウを暫定追加。   
 （注：限定的な実装です。将来削除されるかもしれません。）

  - Files   
    選択されたボリュームに含まれるファイルをディレクトリ単位で簡易表示します。
  - Change Journal   
    選択されたボリュームの変更ジャーナルを表示します。   
    管理者モードで実行時（またはボリュームをFILE_READ_DATAでオープンできた場合）のみ表示されます。

- AboutボックスにWindows Versionを追加。
  (FSWorkbenchと類似のもの)

- DiskLayoutでMBRパーティションのGAP開始位置の表示を修正。

### 0.1.7.0

- Volume Informationウィンドウに "Virtual Disk"グループを追加。   
  ボリュームやドライブが仮想ディスクの場合表示されます。   
  ※現状Dev Driveでアタッチされたの仮想ドライブを認識できません。   

- Disk Drive Informationウィンドウに "Virtual Disk"グループを追加。   
  ドライブが仮想ディスクの場合表示されます。

- Disk Drive InformationウィンドウのBasicグループにBusTypeを追加。

- Volumes,MS-DOS Drives,Physical Drivesの各ウィンドウで仮想ボリューム、ドライブの項目を識別できる様にした。   
  現在は青文字で表示されます。   
  ※現状Dev Driveでアタッチされたの仮想ドライブを認識できません。   

- Volumesウィンドウで、Dirtyビットがセットされているボリュームの配色を調整。

- MS-DOS DrivesウィンドウでもDirtyビットがセットされているドライブを識別できる様にした。

- SimpleHexDumpとMountedDeviceのリストカラムにあった不要なスプリットボタン属性を削除。

### 0.1.6.0

- ボリューム情報に "USN Journal Data"グループを追加。   
  管理者モードで実行時（またはボリュームをFILE_READ_DATAでオープンできた場合）のみ表示されます。

- Volumes,Volume Informationウィンドウで、メディアのセットされていない光学デバイスドライブ(CD/DVD/BDなど)にアクセスすると、ウィンドウを開くたびにボリュームハンドルがリークするする不具合を修正。

- Volumes,Volume Informationウィンドウで、メディアのセットされていない光学デバイスドライブ(CD/DVD/BDなど)の情報を一部取得できていなかった不具合を修正。

### 0.1.5.0

- ボリューム情報に "System Control"グループを追加。

- ボリューム情報に "Quota"グループを追加。   
  管理者モードで実行時（またはボリュームをFILE_READ_DATAでオープンできた場合）のみ表示されます。

- Sector/Cluster Dumpウィンドウを暫定追加。   
  管理者モードで実行時（またはボリュームをFILE_READ_DATAでオープンできた場合）のみ利用可能です。Volumes,MS-DOS Drives,Physical Drives,Disk Drive Layout各ウィンドウから開くことができます。   
 （注：限定的な実装です。将来削除されるかもしれません。）

- Minifilter Driverウィンドウを暫定追加。管理者モードで実行時のみ利用可能。   
 （注：限定的な実装です。将来削除されるかもしれません。）

### 0.1.4.0

- File System Statisticsウィンドウを追加。   
  VolumesまたはMS-DOS Drivesウィンドウでボリュームやドライブを選択し、メニューまたはコンテキストメニューから\[File System Statistics\]を選択します。

### 0.1.3.0

- DLLの名称変更。 fsvolumeinfo.dll -> fsvolumehelp.dll

- CSimpleValArrayはATLとクラス名が重複するため、CValArrayに変更。

- Disk Drive Information ウィンドウでパーティション情報にDOSドライブレターが表示されていなかった不具合を修正。

- コード整理、細かい不具合修正など。

### 0.1.2.1

- Aboutダイアログに表示されるSystem Boot Timeを、日時をローカル時間で取得した後、再度ローカル時間に変換して表示していた不具合を修正。

### 0.1.2.0

- VolumeList,DriveListに\[Usage\] (使用量)列を追加。

- Volume InformationでReFSのボリュームを表示した場合、REFS_VOLUME_DATA_BUFFER情報の表示を追加。

- DriveLayoutでのメモリリークを修正。

- 共通ライブラリを更新。

- その他コード整理。

### 0.1.1.0

- ボリュームや物理ドライブから開く情報ウィンドウを、ボリューム/ドライブ毎の単一ウィンドウ（シングルトン）に変更（以前は同じボリューム/ドライブのウィンドウを複数開くことができた）。

- MDI子ウィンドウを最大化している時に新しいウィンドウを開
いた時、メインメニューがちらつく現象を回避。

- その他コード整理、スペルミス修正など。 

### 0.1.0.0

- GitHubに公開。

