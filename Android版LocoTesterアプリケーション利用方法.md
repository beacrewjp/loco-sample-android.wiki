## Android版LocoTesterサンプルソースコード

https://github.com/beacrewjp/loco-sample-android/tree/master/LocoTester

## LocoTesterアプリケーションとは?

LocoTesterアプリケーションは、LocoSDKについて一通りの機能を確認可能なアプリケーションとなっており、LocoSDKの実装例としても、ご利用頂けます。

## 動作までのフロー

前提条件として、Locoの利用契約が終了しているお客様を対象としております。

1. 管理画面で設定を行う
2. ビーコンの準備を行う
3. SDK SECRETを取得
4. LocoTesterアプリケーションへSDK SECRETを設定
5. Gradleファイルの編集
6. ビルド -> 動作（Beacon電波を拾う為には実機が必要です）

## アプリケーションを動作させる為の管理画面設定例

### Apps設定

1. メニューよりAppsを選択し、画面内のCreateボタンをクリック
2. NAME（アプリケーション名）を入力
3. PLAN（プラン）を選択
4. お客様のアプリで使用したい BUNDLE ID を入力
5. 保存

#### 画面入力例

![apps](https://user-images.githubusercontent.com/19451124/77027036-7e3cfd00-69d8-11ea-843d-b5faf3ae76ca.png)

### Beacons設定

1. メニューよりBeaconsを選択し、画面内の設定したいビーコンをクリック
2. UUIDを編集
3. Majorを編集
4. Minorを編集
5. 保存

#### 画面入力例

![ec4c297d-b4b3-4edd-984a-36b1816171f0-3](https://user-images.githubusercontent.com/3189751/42010154-4e535932-7ac8-11e8-8382-cbfd8529a06f.png)

### Clusters設定

1. メニューよりClustersを選択し、画面内のCreateボタンをクリック
2. NAME（クラスター名）を入力
3. PARENTを設定（階層構造を持たないクラスターであれば無設定）
3. TAGを設定（FACILITY）
5. IMAGE(MAP画像）を設定（ビーコンの位置を設定しないのであれば無設定）
6. クラスターにビーコンを設定（左ペインより右へドラッグ）
4. 保存

#### 画面入力例

![image](https://user-images.githubusercontent.com/19451124/77029382-ebec2780-69de-11ea-94b9-ae15fcbff1f8.png)

### Regions設定

1. メニューよりRegionsを選択し、画面内のCreateボタンをクリック
2. NAME（リージョン名）を入力
3. TYPEを選択（BEACON）
4. UUIDを入力（Beaconsにて設定を行なったUUID）
5. 保存

#### 画面入力例

![image](https://user-images.githubusercontent.com/19451124/77034826-4a6cd200-69ee-11ea-9f63-4cb24bbd7dc2.png)

### Actions設定

1. メニューよりActionsを選択し、画面内のCreateボタンをクリック
2. NAME（アクション名）を入力
3. INTERVALを入力(アクションが発生する間隔)
4. PARAMETERSへKEY,VALUE値を入力
5. 保存

#### 画面入力例

![image](https://user-images.githubusercontent.com/19451124/77035001-c6ffb080-69ee-11ea-82e8-01f452aa2a95.png)

### 構成管理設定

1. メニューよりAppsを選択し、画面内のBUILD STRUCTUREボタンをクリック
2. 上段のクラスタ設定にて、作成したクラスタを左枠から右枠へ移動
3. 下段のリージョン設定にて、作成したリージョンを左枠から右枠へ移動
4. 3にて移動したリージョンの設定ボタンをクリック
5. IN ACTION枠にて、 Actionsにて作成を行なったアクションを選択
6. 画面上の保存ボタンをクリックし設定保存

#### 画面入力例1（利用クラスタ設定）

![image](https://user-images.githubusercontent.com/19451124/77036443-89048b80-69f2-11ea-8026-eb17654ea654.png)

#### 画面入力例2（リージョンアクション設定）

![image](https://user-images.githubusercontent.com/19451124/77036493-a174a600-69f2-11ea-882b-eac026bb4e2f.png)

## 2.ビーコンの用意

### ビーコンを利用する場合

ビーコンの販売・レンタルプランがございますのでメールにてお問い合わせください。  
E-MAIL：support@beacrew.jp

### アプリケーションを利用する場合

当LocoTesterアプリにてビーコンの送信機能がございます。  
※１台で送信と受信は出来ませんので、送信側で１台、受信側で１台端末をご用意ください。

## 3.SDK SECRETの取得

1. 管理画面にアクセスしログインしてください（※ログイン情報はご契約時にお渡し）
2. メニューよりAppsを選択の上、新規作成
3. 作成後、一覧より該当のアプリケーションを選択
4. 以下、詳細画面にて`SDK SECRET`をクリップボードにコピーします。

<img width="1679" alt="_2018-06-25_14_21_36-2" src="https://user-images.githubusercontent.com/3189751/41831925-b68f88ea-7884-11e8-80ee-9a849dcbe465.png">

## 4.SDK SECRETの設定

`/LocoTester/app/src/main/java/jp/beacrew/locotester/MainActivity.java`

    // 以下"ENTER YOUR SDK SECRET"へ前段「SDK SECRETキーの取得」で取得したキーを入力してください
    line49: private String APIKEY = "ENTER YOUR SDK SECRET";

## 5.gradleファイルの設定

`/LocoTester/app/build.gradle`

    // [アプリケーションを動作させる為の管理画面設定例][Apps設定]にて入力したbundle_idを指定してください。
    line7: applicationId "jp.beacrew.locotester"

## 6.アプリケーション起動

アプリケーションを実機にてビルドし、LocoTesterアプリケーションを起動します。
ビーコン電波を拾うことで、捉えたビーコンの情報や設定したアクションなどがログ画面に表示されます。
また、管理画面にて設定等を変更することで、動作の変化を確認することが可能です。

1. 起動後「Initialize」ボタンをクリックし、設定情報を同期します。  
<img src="https://user-images.githubusercontent.com/3189751/45662563-5e0b5400-bb3d-11e8-9edc-3ffef56f77c5.png" width="400px">

2. 「Scan開始」ボタンをクリック。ビーコン電波をキャッチするとログが出力されます  
<img src="https://user-images.githubusercontent.com/3189751/45662564-5e0b5400-bb3d-11e8-8217-683801f41f56.png" width="400px">

3. 「情報」ボタンをクリックすると、サーバから取得した各種設定値の閲覧が可能です。  
<img src="https://user-images.githubusercontent.com/3189751/45662565-5ea3ea80-bb3d-11e8-98a5-e8d25adf5fa1.png" width="400px">

4. 下段タブメニュー「SIMULATOR」をクリックすると、ビーコン発信モードの利用が可能です。  
<img src="https://user-images.githubusercontent.com/3189751/45662566-5ea3ea80-bb3d-11e8-86d5-89898ec4734b.png" width="400px">

## その他

### Loco管理画面マニュアル

ご契約後にLoco管理画面よりマニュアルのダウンロードが可能です。

### LocoSDKマニュアルリンク

[LocoSDK Android Manual](https://github.com/beacrewjp/loco-sdk-android-distribution/wiki)