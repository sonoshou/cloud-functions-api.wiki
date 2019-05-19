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

