# auth-app-practice

## 概要

COACHTECH 教材 Tutorial 10-1「認証機能 ハンズオン演習」で作成した成果物です。
Laravel Fortifyを使ったログイン・ログアウト・ユーザー登録機能と、認証が必要なダッシュボードを作成しました！

## 使用技術

- PHP 8.x
- Laravel 10.x
- Laravel Fortify（認証）
- MySQL

## 学んだこと

- Laravel Fortify を使ったユーザー登録 / ログイン / ログアウトの仕組み
- auth ミドルウェアでルートを保護する方法
- リダイレクト設定（ログイン後の dashboard、未ログイン時の login）

## 動作確認

動作確認：

❶ブラウザでhttp://localhost/registerにアクセス
❷ユーザー情報を入力して「登録」ボタンをクリック
❸登録が成功し、ダッシュボードに遷移することを確認
❹ログアウトボタンをクリック
❺ウェルカムページ（/）にリダイレクトされることを確認
❻http://localhost/login にアクセスし、登録したメールアドレスとパスワードでログイン
❼ダッシュボードに遷移することを確認
# auth-app-practice
