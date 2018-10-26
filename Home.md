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
## [Development keybinds]()  
## [Push PyPi module]()  
## [Setting key binds]()  
## [Commit your VERSION file]()  
## [Clean builds]()  
## [PyCharm]()  