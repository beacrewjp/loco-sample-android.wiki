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

![dd27e92b-2e93-42c5-b4c6-5b496d455eb3](https://user-images.githubusercontent.com/3189751/42009751-b59afd5e-7ac6-11e8-927e-613d78aa01eb.png)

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
3. TAGを設定（FACILITY）
4. 保存

#### 画面入力例

![1a40c4af-ecb5-4ea7-9fc5-80acac4075bb](https://user-images.githubusercontent.com/3189751/42010368-4d5a68c6-7ac9-11e8-897f-4b61ca427f8b.png)

### Groups設定

1. メニューよりClustersを選択し、画面内のCreateボタンをクリック
2. NAME（グループ名）を入力
3. TAGを選択（FACILITY）
4. PARENTクラスターを選択（Clusters設定にて登録したデータ）
5. 保存

#### 画面入力例

![2315d3b7-ce97-4573-a255-93b64e3c4b81](https://user-images.githubusercontent.com/3189751/42010445-99570680-7ac9-11e8-8f96-9e90b42012e4.png)

### Regions設定

1. メニューよりRegionsを選択し、画面内のCreateボタンをクリック
2. NAME（リージョン名）を入力
3. TYPEを選択（BEACON）
4. UUIDを入力（Beaconsにて設定を行なったUUID）
5. 保存

#### 画面入力例

![3cbab342-5b66-4355-8a2d-3bae706064fc](https://user-images.githubusercontent.com/3189751/42010771-37532200-7acb-11e8-9461-bf3f398446d2.png)

### Actions設定

1. メニューよりActionsを選択し、画面内のCreateボタンをクリック
2. NAME（アクション名）を入力
3. INTERVALを入力(アクションが発生する間隔)
4. PARAMETERSへKEY,VALUE値を入力
5. 保存

#### 画面入力例

![85b33a50-5c06-442d-8c5b-9dee081e2f53](https://user-images.githubusercontent.com/3189751/42010827-7a5f1752-7acb-11e8-92de-17756c0fe694.png)

### 構成管理設定

1. メニューよりAppsを選択し、画面内のBUILD STRUCTUREボタンをクリック
2. 上段のグループ設定にて、作成したグループを左枠から右枠へ移動
3. 下段のリージョン設定にて、作成したリージョンを左枠から右枠へ移動
3. 2にて移動したグループのクラスタ設定ボタンをクリック
4. ビーコンを左枠から右枠へ移動し保存
6. 3にて移動したリージョンの設定ボタンをクリック
7. IN ACTION枠にて、 Actionsにて作成を行なったアクションを選択
5. 画面上の保存ボタンをクリックし設定保存

#### 画面入力例1（利用クラスタ設定）

![eca16903-01ba-4f76-a84b-591d7968bb11-2](https://user-images.githubusercontent.com/3189751/42010950-12879040-7acc-11e8-9fc6-16b274c5cafa.png)

#### 画面入力例2（利用ビーコン設定）

![fc4167a8-2333-4c00-87d5-2c0febbd4a41-2](https://user-images.githubusercontent.com/3189751/42011016-632e0d8a-7acc-11e8-8abf-2a611bc94532.png)

#### 画面入力例3（リージョンアクション設定）

![1c175d7a-8dbc-4378-a8f2-dfcb5c776d03-2](https://user-images.githubusercontent.com/3189751/42011071-b59b0de8-7acc-11e8-9914-0ba09f427032.png)

## 2.ビーコンの用意

### ビーコンを利用する場合

ビーコンの販売・レンタルプランがございますのでメールにてお問い合わせください。  
E-MAIL：support@beacrew.jp

### アプリケーションを利用する場合

iOS,Androidの各ストアにて、BLE Scanner, Beacon Simulator等のビーコンシミュレーターアプリをダウンロードし
UUID, Major, Minor値を設定の上、ビーコンのシミュレートを行なってください。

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
![screenshot_20180918-121622](https://user-images.githubusercontent.com/3189751/45662563-5e0b5400-bb3d-11e8-9edc-3ffef56f77c5.png)

2. 「Scan開始」ボタンをクリック。ビーコン電波をキャッチするとログが出力されます  
![screenshot_20180918-121632](https://user-images.githubusercontent.com/3189751/45662564-5e0b5400-bb3d-11e8-8217-683801f41f56.png)

3. 「情報」ボタンをクリックすると、サーバから取得した各種設定値の閲覧が可能です。  
![screenshot_20180918-121638](https://user-images.githubusercontent.com/3189751/45662565-5ea3ea80-bb3d-11e8-98a5-e8d25adf5fa1.png)

4. 下段タブメニューの「SIMULATOR」をクリックすると、ビーコン発信モードの利用が可能です。
![screenshot_20180918-121644](https://user-images.githubusercontent.com/3189751/45662566-5ea3ea80-bb3d-11e8-86d5-89898ec4734b.png)

## その他

### Loco管理画面マニュアル

ご契約後にLoco管理画面マニュアルは配布しております。

### LocoSDKマニュアルリンク

[LocoSDK Android Manual](https://github.com/beacrewjp/loco-sdk-android-distribution/wiki)