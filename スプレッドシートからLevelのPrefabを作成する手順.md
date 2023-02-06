## HowTo

## 事前準備
### スプレッドシートの文字とPrefabの対応設定を作る[LevelLoaderConvertSettings]

/Assets/Resources/LevelLoaderConvertSettings.asset
![2023-02-04_20h48_49](https://user-images.githubusercontent.com/1007057/216765988-ccc3d01f-3fd7-4839-87e8-6342a1ff31f1.png)
![2023-02-04_20h49_28](https://user-images.githubusercontent.com/1007057/216766073-e53f8059-282b-4194-8b0b-73163351a4e9.png)



## Levelを作る

これは参考用のもの
https://docs.google.com/spreadsheets/d/1YlWy3lIQnnFmZ0C4o4WfT6LYqt-YaMiTrFtv3MNil4I/edit#gid=0

### 手順1
スプレッドシートを用意する。
![2023-02-04_20h47_30](https://user-images.githubusercontent.com/1007057/216765956-82ed7b56-58dc-4d3a-a9a1-915bd34f2c4f.png)

LevelLoaderConvertSettings で設定した文字を入れていく

## 生成する

![2023-02-04_20h46_04](https://user-images.githubusercontent.com/1007057/216765561-9f455e9d-ac3b-4497-809a-d7a25bfc50af.png)

![2023-02-04_20h46_18](https://user-images.githubusercontent.com/1007057/216765563-e64327aa-5350-4285-afad-fdadf404e8af.png)

### SheetIdとSheetNameを入れる

### LoadLevelPatternFromGSSボタンを押す

![2023-02-04_20h52_18](https://user-images.githubusercontent.com/1007057/216766113-e37a2b4f-58f1-49b0-918e-ddac59725a9b.png)

## 注意
完全に何もデータが無い行は端折られてしまうのですべての行にデータを入れる必要があります

## Example

https://docs.google.com/spreadsheets/d/1YlWy3lIQnnFmZ0C4o4WfT6LYqt-YaMiTrFtv3MNil4I/edit#gid=0
![2023-02-04_20h53_12](https://user-images.githubusercontent.com/1007057/216766172-db2c9c64-1719-4bd8-8e0f-362aa40cc80d.png)

設定ファイル
![2023-02-04_20h54_25](https://user-images.githubusercontent.com/1007057/216766198-f9c540c2-404a-480d-9a75-c602fb8d5da6.png)

こういうスプレッドシートの場合はこういうPrefabが生成できます
![2023-02-04_20h53_31](https://user-images.githubusercontent.com/1007057/216766208-7758665c-7e08-40cc-a74a-210786e16eb6.png)




