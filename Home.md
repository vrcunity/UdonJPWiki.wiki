# Udon JP Wiki （仮）

とりあえず作りました。色んな情報が集積されることを祈って。（エスニヤ）

## すぐ使えるUdon集
### SDKのサンプルUdonGraph
#### Empty
近いうちにObjectSyncで不要になりますが、それまではただSynchronize PositionするだけのUdonにくっつけたりして使えます。

#### SendEventOnInteract
ボタン系のインタラクト部分。他のUdonの適当なイベントを呼び出す形で使います。

### UdonSharpのサンプルU#
U#もExamples/Utilitiesに色々使いやすいものがあります

* Synced/GlobalToggleObject
* Synced/MasterToggleObject
* BoneFollower
* InteractToggle
* TrackingDataFollower

### [UdonToolkit](https://github.com/orels1/UdonToolkit/)
汎用U#コードがたくさん詰まっています。もうすぐv1.0.0でもっとパワーアップする見込みですよ。

※ 以下、画像は公式Wikiより引用

![image](https://camo.githubusercontent.com/073cf23ab3dd6186a4e8e189d1af0ac67d0bf903ac17d50396cf4bbbf22b71ad/68747470733a2f2f63646e2e7672636861742e73682f75742f70726f6d6f2f6769746875625f62616e6e65722e706e67)

#### [Universal Action](https://ut.orels.sh/behaviours/misc-behaviours#universal-action)

汎用アクション。とても色々出来ます。アニメーションのTrigger、他のUdonのCustomEventとそのネットワーク同期、オブジェクトのOn/Off、AudioClipの再生、ColliderのOn/Off。発動までの遅延も。

v1では更にアニメーション変数の加減算もできるように。

![image](https://user-images.githubusercontent.com/2088693/117609107-59868480-b19a-11eb-8424-53425db81ffa.png)

#### [Interact Trigger](https://ut.orels.sh/behaviours/misc-behaviours#interact-trigger)
Universal ActionほかUdonのCustomEventを呼び出す形で使います。Networkedの機能もあるよ。Master/Owner Onlyや1回のみ発動とかも。

![image](https://user-images.githubusercontent.com/2088693/117609135-686d3700-b19a-11eb-8118-f81e7de2e288.png)

### [Universal Tracker](https://ut.orels.sh/behaviours/misc-behaviours#universal-tracker)

プレイヤー、その手や頭、ボーン。色んな所にくっつけられるよ。Lerped Followerはなめらかについてくるはず。

![image](https://user-images.githubusercontent.com/2088693/117609198-7f138e00-b19a-11eb-9541-fcceec5ad49a.png)


#### その他いろいろ
Trigger系

* Networked: LocalのトリガーをリレーしてNetworkedに
* Area: ColliderのEnter/Exit
* Object Boundary
* Platform: VRとかDesktopとか

Action系

* Secret: 指定した名前のプレイヤーにだけ

他にもSkyboxやFogの設定、高機能カメラ（Deep Blueにあるあれ）、飛行などなど。

UdonToolkitは独自のInspectorを提供しています。設定すればすごい便利になります。Attributeだけで高機能Inspectorが組み込まれるので、U#書きにも嬉しい。
![image](https://user-images.githubusercontent.com/2088693/117609267-a2d6d400-b19a-11eb-8d28-0221a7529deb.png)
![image](https://user-images.githubusercontent.com/2088693/117609283-aff3c300-b19a-11eb-8480-62a52081076f.png)

### ビデオプレイヤー
#### [USharpVideo](https://github.com/MerlinVR/USharpVideo)
UdonSharpの作者さんによるビデオプレイヤー。シークバーや、最初に再生されるDefault Playlist機能があります。

#### [iwaSync3 ビデオプレイヤー](https://booth.pm/ja/items/2666275)
日本でおなじみ。





