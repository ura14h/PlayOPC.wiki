## Documents

These documents are written in Japanese.

* [Developer Note](https://github.com/ura14h/PlayOPC/blob/master/Documents/DeveloperNote.md)
* [Instruction Manual](https://github.com/ura14h/PlayOPC/blob/master/Documents/InstructionManual.md)
* [Implementation Status](https://github.com/ura14h/PlayOPC/blob/master/Documents/ImplementationStatus.md)

## Camera Tips

### JP: AIR A01 のネットワーク設定を購入時の状態にリセットする方法

1. 電源をオフにします。
2. マイクロSDカードを取り出します。
3. レンズ取り外しレバーを引きっぱなしにします。
4. シャッターボタンを押しっぱなしにします。
5. 電源ボタンを一回押します。
6. LEDインジゲーターが青く点灯しすぐに消灯します。
7. 再び電源を入れます。
8. ネットワークの設定が工場出荷の状態に復元されます。

AIR-A01を工場出荷時のデフォルト設定にリセットすると、Bluetoothパスコードは「000000」になります。

### EN: How to reset AIR A01 network settings to factory default settings

1. Turn off the power.
2. Remove the micro SD card.
3. Pull and hold the lens release lever.
4. Press and hold the shutter button.
5. Press the power button once.
6. The LED indicator will turn blue and turn off immediately.
7. Turn on the power again.
8. The network settings are restored to the factory default settings.

If you reset the AIR-A01 to the factory default settings, the Bluetooth passcode will be "000000".

## Trouble Shooting

### Xcode cannot build the project. Xcode says 'Failed to code sign ...'

このリポジトリをgit cloneしてそのまま実機で実行しようとするとXcodeのエラーになる場合があります。

Xcodeのエラーメッセージはこんな感じです:

> Failed to code sign "PlayOPC".
>
> No valid signing identities (i.e. certificate and private key pair) matching the team ID "XXXXXXXXXX" were found.
>
> Xcode can attempt to fix this issue.

このエラーの対処方法は次のような手順で修正できる場合があります。

1. エラーメッセージの``Fix Issue``では完全に修正されないかもしれないので、手動で訂正するため``Cancel``をクリックします。
2. Project NavigatorからPlayOPCをクリック、さらにTARGETSからPlayOPCをクリックして、プロジェクト設定を開きます。
3. GeneralタブをクリックしてIdentityセクションにある``Team``の設定を *自分のチームID* に選択しなおします。
4. Xcodeを再起動します。

エラーメッセージのダイアログで``Fix Issue``を選択してしまった場合はXcodeによる修復が完全ではないかもしれません。Xcodeの再起動後もなおビルドできない場合は、Xcodeを終了させてから``PlayOPC.xcodeproj/project.pbxproj``をエディタで開いて、``DevelopmentTeam``キーの値が自分のチームIDに修正し保存します。

念のため、自分専用のブランチ(例えばprivateブランチ)に切り替えておくと良いでしょう。

    git checkout -b private
