## Google Cloud Functions

### 1-1. Google スプレッドシートの作成

- ウェブ上からGoogle スプレッドシートを作成する。
- 作成後は、ファイル名とシート名を記述する。
  - シート名はアクセス時に使う。



### 1-2. データを作成する

| index | id     | name | sex  | age                 | Datetime | is_deleted |
| ----- | ------ | ---- | ---- | ------------------- | -------- | ---------- |
| 1     | taro   | M    | 29   | 2019-05-01 01:23:56 | FALSE    |            |
| 2     | hanako | F    | 30   | 2019-05-06 21:13:55 | FALSE    |            |



### 1-3. スクリプトエディタを開く

- `[ツール]→[スクリプトエディタ]` を開く



### 1-4. コードを記述する

```javascript
function doGet(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('UserTable');
  var lastRow = sheet.getLastRow();
  
  if (typeof e.parameter.index === "undefined") {
    // すべてのデータを返却する。
    var range = sheet.getRange(2, 1, lastRow-1, 7);
    return ContentService.createTextOutput(JSON.stringify(range.getValues()));
  } else if (typeof e.parameter.index === "string") {
    // indexを探して、その行のデータを返却する。
    for(var i=1;i<=lastRow;i++){
      if(sheet.getRange(i,1).getValue() == e.parameter.index){
        var range = sheet.getRange(i, 1, 1, 7);
      }
    }
    if (typeof range !== "undefined") {
      return ContentService.createTextOutput(JSON.stringify(range.getValues()));
    } else{
      // indexを探したが、データがなかった場合
      return ContentService.createTextOutput("404");
    }
  } else {
    // google functions を経由するため、到達不可能な返却値。
    return ContentService.createTextOutput("error");
  }
}

function doPost(e) {
  // post で送ったデータは postData.contents に保存されている
  var contents = JSON.parse(e.postData.contents);

  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('UserTable');
  var lastRow = sheet.getLastRow();
  
  switch (contents.method) {
    case 'POST':
      // appendRowで行の最後にデータを挿入する。
      sheet.appendRow([sheet.getLastRow(), contents.id, contents.name, contents.sex, contents.age, contents.datetime, 'FALSE']);
      var range = sheet.getRange(lastRow+1, 1, 1, 7);
      return ContentService.createTextOutput(JSON.stringify(range.getValues()));
    case 'PUT':
      // indexを探して、その行のデータを全て書き換える。
      for(var i=1;i<=lastRow;i++){
        if(sheet.getRange(i,1).getValue() == contents.index){
          sheet.getRange(i,2).setValue(contents.id);
          sheet.getRange(i,3).setValue(contents.name);
          sheet.getRange(i,4).setValue(contents.sex);
          sheet.getRange(i,5).setValue(contents.age);
          sheet.getRange(i,6).setValue(contents.datetime);
          sheet.getRange(i,7).setValue(contents.is_deleted);
          isUpdated = true;
        }
      }
      if (isUpdated) {
        return ContentService.createTextOutput("204");
      } else {
        // indexを探したが、データがなかった場合
        return ContentService.createTextOutput("404");
      }
    case 'PATCH':
      // indexを探して、その行のデータを一部更新する。
      var isUpdated = false;
      for(var i=1;i<=lastRow;i++){
        if(sheet.getRange(i,1).getValue() == contents.index){
          if (typeof contents.id !== "undefined") sheet.getRange(i,2).setValue(contents.id);
          if (typeof contents.name !== "undefined") sheet.getRange(i,3).setValue(contents.name);
          if (typeof contents.sex !== "undefined") sheet.getRange(i,4).setValue(contents.sex);
          if (typeof contents.age !== "undefined") sheet.getRange(i,5).setValue(contents.age);
          if (typeof contents.datetime !== "undefined") sheet.getRange(i,6).setValue(contents.datetime);
          if (typeof contents.is_deleted !== "undefined") sheet.getRange(i,7).setValue(contents.is_deleted);
          isUpdated = true;
        }
      }
      if (isUpdated) {
        return ContentService.createTextOutput("204");
      } else {
        // indexを探したが、データがなかった場合
        return ContentService.createTextOutput("404");
      }
    case 'DELETE':
      // indexを探して、その行のデータに削除フラグをつける。
      var isDeleted = false;
      for(var i=1;i<=lastRow;i++){
        if(sheet.getRange(i,1).getValue() == contents.index){
          sheet.getRange(i,7).setValue("TRUE");
          isDeleted = true;
        }
      }
      if (isDeleted) {
        return ContentService.createTextOutput("204");
      }
      else {
        // indexを探したが、データがなかった場合
        return ContentService.createTextOutput("404");
      }
    default:
      // google functions を経由するため、到達不可能な返却値。
      return ContentService.createTextOutput("error");
  }
}
```



### 1-5. コードをデプロイする

- `[公開]→[ウェブアプリケーションとして導入]`
  - `アプリケーションにアクセスできるユーザ`に
    **全員（匿名ユーザーを含む）** を指定する。



### 1-6. デプロイされたAPIにアクセスする

- `https://script.googleusercontent.com/macros/`から始まるAPIが作成されたので、試しにアクセスしてみる。
- 以下はアクセスした時のレスポンスの例

```json
[
	[
		1,
		"sonoda",
		"苑田翔吾",
		"M",
		"29",
		"2019-05-01 1:23:56",
                false
	],
  [
		2,
		"naho",
		"なほ",
		"F",
		"30",
		"2019-05-06 21:13:55",
                false
	]
]
```



## サンプルAPIの仕様

### [GET]ユーザ一覧取得

- `/users`
  - 正常の場合、httpステータスコード`200`を返却して、全ユーザのデータを配列で返却する。
- サンプルクエリ（GET）

```json
[
    {
        "index": 1,
        "id": "taro",
        "name": "山田太郎",
        "sex": "M",
        "age": "29",
        "datetime": "2019-05-01 01:23:56",
        "is_deleted": false
    },
    {
        "index": 2,
        "id": "hanako",
        "name": "山田花子",
        "sex": "F",
        "age": 30,
        "datetime": "2019-05-06 21:13:55",
        "is_deleted": false
    }
]
```



### [POST]ユーザ追加

- `/users`
  - 正常の場合、httpステータスコード`201`を返却して、追加したユーザのデータを返却する。
- サンプルクエリ（POST）

```json
{
	"id": "tanaka",
	"name": "田中太郎",
	"sex": "M",
	"age": "12"
}
```



- サンプルレスポンス

```json
{
    "index": 3,
    "id": "tanaka",
    "name": "田中太郎",
    "sex": "M",
    "age": 12,
    "datetime": "2019-05-12 22:44:04",
    "is_deleted": false
}
```



### [GET]ユーザ取得

- `/users/[num]`
  - 正常の場合、httpステータスコード`200`を返却して、取得したユーザのデータを返却する。
- サンプルレスポンス

```json
{
    "index": 1,
    "id": "taro",
    "name": "山田太郎",
    "sex": "M",
    "age": "29",
    "datetime": "2019-05-01 01:23:56",
    "is_deleted": false
}
```



### [PUT]ユーザ全更新

- `/users/[num]`
  - 正常の場合、httpステータスコード`204`を返却する。
- サンプルクエリ（PUT）

```json
{
	"id": "jiro",
	"name": "山田次郎",
	"sex": "M",
	"age": "26",
	"datetime": "2019-05-04 01:23:56",
	"is_deleted": "FALSE"
}
```



### [PATCH]ユーザ一部更新

- `/users/[num]`
  - 正常の場合、httpステータスコード`204`を返却する。
- サンプルクエリ（PATCH）

```json
{
	"name": "山田二郎"
}
```



### [DELETE]ユーザ削除

- `/users/[num]`
  - 正常の場合、httpステータスコード`204`を返却する。

