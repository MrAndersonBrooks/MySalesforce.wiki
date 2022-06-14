### ファイル準備
下記の2ファイルを準備する

- destructiveChanges.xml

例) Apexファイル(ApexClassName1、ApexClassName1Test、ApexClassName2、ApexClassName2Test)、トリガー(ApexTriggerName)、LWC(LWCFileName)を削除する手順

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
	<types>
	    <members>ApexClassName1</members>
	    <members>ApexClassName1Test</members>
	    <members>ApexClassName2</members>
	    <members>ApexClassName2Test</members>
	    <name>ApexClass</name>
	</types>
	<types>
	    <members>ApexTriggerName</members>
	    <name>ApexTrigger</name>
	</types>
        <types>
            <members>LWCFileName</members>
            <name>LightningComponentBundle</name>
        </types>
    <version>51.0</version>
</Package>
```
複数のファイルを削除する場合は`members`を複数にすればOK
ApexClassName&ApexTriggerName&LWCFileNameを削除対象のNameに変更する(拡張子は不要)

- package.xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <version>51.0</version>
</Package>
```

これを一つのファイルにまとめてZipファイルにする。
Macの場合は下記コマンドを使ってZip化してください。
`zip -r removecodepkg.zip removecodepkg/`

下のような感じです。

![image](https://user-images.githubusercontent.com/64521504/123655694-2b542580-d86a-11eb-9ed0-9d86c5478d7e.png)

### 本番にデプロイする
- 上記のファイルをworkbench経由でデプロイする。
https://workbench.developerforce.com/login.php?startUrl=%2FrestExplorer.php

- ログインします。
![image](https://user-images.githubusercontent.com/64521504/123656107-96056100-d86a-11eb-9398-1e83d09d9448.png)

- Deployを選択します。
![image](https://user-images.githubusercontent.com/64521504/123656180-a61d4080-d86a-11eb-8d6c-53606bd4b201.png)

- ファイルをアップロードします。
![image](https://user-images.githubusercontent.com/64521504/123656406-dbc22980-d86a-11eb-9145-a1e8f72a01d7.png)
- Rollback On ErrorはTrueにしておくのをお勧めします。
- Test Levelはローカルだと全部のテストを実行する形です。RunSpecifedTestにするとRun Testsで指定するApexTestを実行します。

- Next→Deployで完了です。
![image](https://user-images.githubusercontent.com/64521504/123657092-7458a980-d86b-11eb-815f-01f97b209a9b.png)




