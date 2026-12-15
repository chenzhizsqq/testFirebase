# Android から Firebase を使う

Android から Firebase の各サービスを操作する Kotlin の学習用アプリです。ログイン後のアカウント操作、データの検索、画像の保存を別々の画面で確認できます。

| 画面 | 試したこと |
| --- | --- |
| [Authentication](app/src/main/java/com/example/testfirebase/ui/AuthenticationActivity.kt) | メールアドレスでのアカウント登録、ログイン、パスワード再設定 |
| [Cloud Firestore](app/src/main/java/com/example/testfirebase/ui/FirestoreCrudActivity.kt) | フィールドの値を条件にした検索と、ドキュメント ID を指定した読み書きの違い |
| [Cloud Storage](app/src/main/java/com/example/testfirebase/ui/CloudStorageActivity.kt) | 画像データのアップロードとファイル一覧の取得 |

**実行時の注意**　検証専用の Firebase プロジェクトと、そのアプリに対応する `google-services.json` を用意してください。Firestore の削除ボタンには、テスト用コレクション内の複数のドキュメントを削除する処理が含まれています。

---

## 中文说明

test Firebase

关于Android kotlin 的 firebase 的试用
