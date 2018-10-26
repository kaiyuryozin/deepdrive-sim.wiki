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
[main repo](https://github.com/deepdrive/deepdrive) を　使用する
# [Development]()  
[あなたのGitHubユーザ名をあなたのUnrealアカウントに関連付ける](https://www.unrealengine.com/en-US/ue4-on-github)ことが必要です。
 ## [Windows]()  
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