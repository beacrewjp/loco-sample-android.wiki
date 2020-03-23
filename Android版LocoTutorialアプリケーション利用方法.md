## Android版LocoTutorialサンプルソースコード

https://github.com/beacrewjp/loco-sample-android/tree/master/LocoTutorial

## LocoTutorialアプリケーションとは?

LocoTutorialアプリケーションは、検知したビーコンに合わせWebViewを利用し
商品カタログを表示を行うアプリケーションです。こちらは店舗等での利用を想定した
アプリケーションとなっており、実装サンプルとしてご利用頂けるアプリケーションです。

## 設置イメージ

<img width="1250" alt="2018-09-06 16 02 33" src="https://user-images.githubusercontent.com/3189751/45140617-5a4b0980-b1ee-11e8-95c9-4d25f5658a3a.png">

## 動作までのフロー

前提条件として、Locoの利用契約が終了しているお客様を対象としております。

1. 管理画面で設定を行う
2. ビーコンの準備を行う
3. SDK SECRETを取得
4. TutorialアプリケーションへSDK SECRETを設定
5. ビルド -> 動作（Beacon電波を拾う為には実機が必要です）

## 1.アプリケーションを動作させる為の管理画面設定例

### 1-a.Apps設定

1. メニューよりAppsを選択し、画面内のCreateボタンをクリック
2. NAME（アプリケーション名）を入力
3. PLAN（プラン）を選択
4. BUNDLE IDを入力
5. 保存

#### 画面入力例

![image](https://user-images.githubusercontent.com/19451124/77046384-3af98300-6a06-11ea-8289-5635a9396e6b.png)

### 1-b.Beacons設定

1. メニューよりBeaconsを選択し、画面内の設定したいビーコンをクリック
2. UUIDを編集
3. Majorを編集
4. Minorを編集
5. 保存

* Beacon設定は4件編集が必要になります。

```
> UUID,Major,Minor編集例

name：beacon1, uuid:df96e8fe-c0f1-481b-8c29-42f5ef8d5f19, major:100, minor:1
name：beacon2, uuid:df96e8fe-c0f1-481b-8c29-42f5ef8d5f19, major:100, minor:2
name：beacon3, uuid:dc3cea98-0554-4b08-8785-e5d47a461aa1, major:200, minor:1
name：beacon4, uuid:dc3cea98-0554-4b08-8785-e5d47a461aa1, major:200, minor:2
```

#### 画面入力例

![2018-09-06 15 48 11](https://user-images.githubusercontent.com/3189751/45139928-51593880-b1ec-11e8-9919-3d7f85ce041d.png)

### 1-c.Clusters設定
親クラスター
1. メニューよりClustersを選択し、画面内のCreateボタンをクリック
2. NAME（クラスター名）を入力
3. TAGを設定
4. 保存
   
子クラスター
1. メニューよりClustersを選択し、画面内のCreateボタンをクリック
2. NAME（クラスター名）を入力
3. PARENTを設定（親クラスターを設定）
4. TAGを設定
5. IMAGE(MAP画像）を設定（ビーコンの位置を設定しないのであれば無設定）
6. クラスターにビーコンを設定（左ペインより右へドラッグ）
7. 保存

* Cluster設定は3件編集が必要になります。

```
> 設定例

設定1：店舗A向け（親クラスターで登録）
設定2：フロア1向け（子クラスターで登録）
設定3：フロア2向け（子クラスターで登録）
```

#### 画面入力例
親クラスター
![image](https://user-images.githubusercontent.com/19451124/77271809-f5cd9d80-6cf2-11ea-9a5e-48bee8a0455f.png)

子クラスター
![image](https://user-images.githubusercontent.com/19451124/77273654-79898900-6cf7-11ea-8ea3-63fab7ded77d.png)

### 1-e.Regions設定

1. メニューよりRegionsを選択し、画面内のCreateボタンをクリック
2. NAME（リージョン名）を入力
3. TYPEを選択（BEACON）
4. UUIDを入力（Beaconsにて設定を行なったUUID）
5. 保存

* Region設定は2件編集が必要になります。

```
> 設定例

name：region1, uuid:df96e8fe-c0f1-481b-8c29-42f5ef8d5f19
name：region2, uuid:dc3cea98-0554-4b08-8785-e5d47a461aa1
```

#### 画面入力例

![3cbab342-5b66-4355-8a2d-3bae706064fc](https://user-images.githubusercontent.com/3189751/42010771-37532200-7acb-11e8-9461-bf3f398446d2.png)

### 1-f.Actions設定

1. メニューよりActionsを選択し、画面内のCreateボタンをクリック
2. NAME（アクション名）を入力
3. INTERVALを入力(アクションが発生する間隔)
4. PARAMETERSへKEY,VALUE値を入力
5. 保存

* Action設定は6件登録が必要になります。それぞれ以下を参考に設定してください。  

```
> PARAMS設定例

name: BeaconAction1, interval: 60,  Param1[key: type, value: web],  Param2[key: page, value: product_a]
name: BeaconAction2, interval: 60,  Param1[key: type, value: web],  Param2[key: page, value: product_b]
name: BeaconAction3, interval: 60,  Param1[key: type, value: web],  Param2[key: page, value: product_d]
name: BeaconAction4, interval: 60,  Param1[key: type, value: web],  Param2[key: page, value: product_d]
name: Enter-Shop-A,  interval: 300, Param1[key: type, value: push], Param2[key: message, value: Shop-A]
name: Enter-Shop-B,  interval: 300, Param1[key: type, value: push], Param2[key: message, value: Shop-B]
```

#### 画面入力例

![85b33a50-5c06-442d-8c5b-9dee081e2f53](https://user-images.githubusercontent.com/3189751/42010827-7a5f1752-7acb-11e8-92de-17756c0fe694.png)

### 1-g.構成管理設定

1. メニューよりAppsを選択し、画面内のBUILD STRUCTUREボタンをクリック
2. 上段のクラスタ設定にて、作成したクラスタを左枠から右枠へ移動
3. 下段のリージョン設定にて、作成したリージョンを左枠から右枠へ移動
4. 2にて移動したクラスタのクラスタ設定ボタンをクリック
5. クラスタに設定済みのビーコン一覧が表示されるのでビーコン設定ボタンをクリック
6. ACTION枠にて、 Actionsにて作成を行なったアクションを選択(ビーコンアクション）
7. 3にて移動したリージョンの設定ボタンをクリック
8. ACTION枠にて、 Actionsにて作成を行なったアクションを選択（リージョンアクション）
9. 画面上の保存ボタンをクリックし設定保存

#### 画面入力例1
利用クラスタ設定
![image](https://user-images.githubusercontent.com/19451124/77286473-a13c1980-6d16-11ea-92be-010a1942c1b3.png)

利用リージョン設定
![image](https://user-images.githubusercontent.com/19451124/77286571-df393d80-6d16-11ea-8883-aca155b544fb.png)

#### 画面入力例2（ビーコンアクション設定）

各ビーコンの設定ボタン（歯車マーク）をクリックして、それぞれにアクションを割り当てます
![image](https://user-images.githubusercontent.com/19451124/77286781-57076800-6d17-11ea-8c08-5317f9218b0a.png)

![image](https://user-images.githubusercontent.com/19451124/77286859-88803380-6d17-11ea-9dcc-556655e29397.png)

#### 画面入力例3（リージョンアクション設定）
各リージョンの設定ボタン（歯車マーク）をクリックして、それぞれにアクションを割り当てます
![image](https://user-images.githubusercontent.com/19451124/77286949-c9784800-6d17-11ea-93c7-844afafed342.png)

## 2.ビーコンの用意

### ビーコンを利用する場合

ビーコンの販売・レンタルプランがございますのでメールにてお問い合わせください。  
E-MAIL：support@beacrew.jp

### ビーコンシミュレーターアプリを利用する場合

iOS,Androidの各ストアにて、BLE Scanner, Beacon Simulator等のビーコンシミュレーターアプリをダウンロードし
UUID, Major, Minor値を設定の上、ビーコンのシミュレートを行なってください。

## 3.SDK SECRETの取得

1. 管理画面にアクセスしログインしてください（※ログイン情報はご契約時にお渡し）
2. メニューよりAppsを選択の上、新規作成
3. 作成後、一覧より該当のアプリケーションを選択
4. 以下、詳細画面にて`SDK SECRET`をクリップボードにコピーします。

<img width="1679" alt="_2018-06-25_14_21_36-2" src="https://user-images.githubusercontent.com/3189751/41831925-b68f88ea-7884-11e8-80ee-9a849dcbe465.png">

## 4.SDK SECRETの設定

`/LocoTutorial/app/src/main/java/jp/beacrew/locotutorial/MainActivity.java`

```
    // 以下"ENTER YOUR SDK SECRET"へ前段「SDK SECRETの取得」で取得したキーを入力してください
    line35: private String APIKEY ="ENTER YOUR SDK SECRET";
```

## 5.gradleファイルの設定

`/LocoTutorial/app/build.gradle`

    // [アプリケーションを動作させる為の管理画面設定例][Apps設定]にて入力したbundle_idを指定してください。
    line8: applicationId "jp.beacrew.locotutorial"

## 6.アプリケーション起動

アプリケーションを実機にてビルドすることで、LocoTutorialアプリケーションが起動し
ビーコン電波をキャッチした際に、ビーコンに応じたWebPageが出力されます。

## その他

### Loco管理画面マニュアル

ご契約後にLoco管理画面マニュアルは配布しております。

### LocoSDKマニュアルリンク

[LocoSDK Android Manual](https://github.com/beacrewjp/loco-sdk-android-distribution/wiki)
