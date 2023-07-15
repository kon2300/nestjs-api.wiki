```mermaid

erDiagram

users {
  string id PK
  varchar(40) email "メールアドレス"
  varchar(60) password "パスワード"
  varchar(40) salt "ハッシュ"
  varchar(120) file_path "S3のファイルパス"
  datetime created_at
  datetime updated_at
}

```