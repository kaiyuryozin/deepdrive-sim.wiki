Welcome to the deepdrive-sim wiki!

# [Deepdrive sim]()
UnrealベースのシミュレータとDeepdriveのPythonインタフェース

* [Usage]()  
* [Development]()  
  * [Windows]()  
  * [Linux]()  
    * [Build Unreal]()  
    * [Run]()  
  * [Building the Python Extension]()  
  * [Development keybinds]()  
  * [Push PyPi module]()  
  * [Setting key binds]()  
  * [Commit your VERSION file]()  
  * [Clean builds]()  
  * [PyCharm]()  
# [Usage]()  
[main repo](https://github.com/deepdrive/deepdrive) を使用する
# [Development]()  
[あなたのGitHubユーザ名をあなたのUnrealアカウントに関連付ける](https://www.unrealengine.com/en-US/ue4-on-github)ことが必要です。
 ## [Windows]()  
* C ++ビルドツールでVisual Studio 2015を使用する
* Launcher -> Unreal Enngine tab -> Libraryを使用してUnreal v4.14を入手
* Epic LauncherのMarketplaceからSubstance Pluginをインストールする
* rc.exeがPATHにあることを確認してください。  
　これらの手順に従わない場合は、Visual Studio 11、x86の代わりにVisual Studio 14.0およびx64を使用してください。
* Unrealを開いてDeepDrive.uprojectを開きます - エラーがある場合は、詳細については保存済み/ログをチェックしてください
* Visual Studioプロジェクトの更新/作成
* Windowsでは、DeepDriveプロジェクトを右クリックしてスタートアッププロジェクトとして設定し、デバッグします。
* ウィンドウがフォーカスされていないときにゲームをフルスピードで実行する
  * Uncheck Edit->Editor Preferences->Use Less CPU のチェックを外します
* Unrealでプロジェクトを開くと、SubstanceテクスチャがWindows専用のバージョンに更新されます。 
* これらのファイルが変更されたことを確認したら、次のコマンドを実行してチェックインしないようにすることができます
```
cd Content/TuningCars/Materials/Hangar/material/Substance
git update-index --assume-unchanged $(git ls-files | tr '\n' ' ')
```

 ## [Linux]()  
LinuxのUnreal Editorは動作しますが、Windowsと同じではありません。したがって、Windowsでほとんどの開発を行い、その後Linuxでテスト/バグ修正するのが最も簡単です。
* Substance Plugin 4.14.0.17を使用してAllegorithmic版のUnrealをクローン：
```
git clone git@github.com:Allegorithmic/UnrealEngine --branch 4.14.0.17
# or if you are using http: 
# git clone https://github.com/Allegorithmic/UnrealEngine --branch 4.14.0.17
```
* [Build Unreal]()  
```
cd UnrealEngine
./Setup.sh && ./GenerateProjectFiles.sh && make  # Takes about an hour
```
[ここ](https://wiki.unrealengine.com/Building_On_Linux)にUnrealを構築する方法について詳しく説明されていますが、上記のコマンドで十分です。
* [Run]()  
```
./Engine/Binaries/Linux/UE4Editor
```
## [Building the Python Extension]()  
```
cd Plugins/DeepDrivePlugin/Source/DeepDrivePython
python build/build.py --type dev
```
これは、Unrealプロジェクトを構築する際にも自動的に行われます。  

## [Development keybinds]()  

（通常のキーバインドと同じですが）

* <kbd>p</kbd> - Pause (not Esc)
* <kbd>Esc</kbd> - Quit
* <kbd>Shift</kbd>+<kbd>F1</kbd> - Regain mouse control

## [Push PyPi module]()  
```
git push origin master && git push origin master:release
```

## [Setting key binds]()  

Unreal-> Project Settings-> Input-> Action MappingまたはBlueprints-> Find（現在の青写真のみの検索のチェックを外して）を選択し、入力キー、つまりJを検索します。  

## [Commit your VERSION file]()  

Unrealバイナリアップロードが自動化されるまで、VERSIONファイルの変更がプッシュされない限り、サーバとクライアントのバージョンは一致しません。 これは、クライアントのバージョンが最新のgitタイムスタンプによって決定され、サーバーのバージョンがVERSIONファイルによって決定されるためです。 VERSIONファイルはビルド時に自動的に更新されるので、それを押すだけです。 あなたがVERSIONファイルをプッシュしてはならないのは、単にシムをパッケージ化してアップロードするときだけです。

## [Clean builds]()  

変更を取り込んだ後、特にプラグインにclean.shまたはclean.batを実行するのは、Unrealは古いバイナリを擬似的にキャッシュするためです。

## [PyCharm]()  

PycharmでUnrealプロジェクトを開く場合は、Project Structureのプロジェクトの「Excluded」ディレクトリにバイナリ、ビルド、コンテンツ、中級、および保存を追加するか、右クリックして「Mark Directory as」=>「Excluded」を選択します。 これらの大きなバイナリディレクトリをプロジェクトに保存すると、PyCharmによってインデックスが作成されます。