## Documents

These documents are written in Japanese.

* [Developer Note](https://github.com/ura14h/PlayOPC/blob/master/Documents/DeveloperNote.md)
* [Instruction Manual](https://github.com/ura14h/PlayOPC/blob/master/Documents/InstructionManual.md)
* [Implementation Status](https://github.com/ura14h/PlayOPC/blob/master/Documents/ImplementationStatus.md)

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
