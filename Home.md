EventHandler.js は、DOM の addEventListener, removeEventListener を抽象化し整地したものです。
DOM のイベントハンドラによく似た機能を、ライブラリに導入することができます。

## EventHandler の特徴

- DOM Node 以外でも利用できます
- 取り扱うイベントタイプを明記してから使用します `new EventHandler(eventTypes)`
- [on](EventHandler#eventhandlerprototypeon)/[off](EventHandler#eventhandlerprototypeoff) でイベントハンドラを設定/解除できます

- [EventHandler#list](EventHandler#eventhandlerprototypelist) でイベントハンドラを列挙できます
- [EventHandler#clear](EventHandler#eventhandlerprototypeclear) でイベントハンドラを一斉に削除できます


