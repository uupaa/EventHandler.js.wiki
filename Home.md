EventHandler.js は、DOM の addEventListener, removeEventListener, dispatchEvent を抽象化し汎用性を持たせたものです。  
DOM のイベントハンドラによく似た機能を、ライブラリに導入することができます。

```js
function a1(event) {
    console.log("call a1. detail: " + JSON.stringify(event.detail));
}
function a2(event) {
    console.log("call a2. detail: " + JSON.stringify(event.detail));
}

var event = new EventHandler(["EventTypeA", "EventTypeB"]);

event.on("EventTypeA", a1);
event.on("EventTypeA", a2);
event.fire("EventTypeA", { foo: 1 }); // call a1 and a2 functions with event.detail = { foo: 1 }
event.know("EventTypeB"); // -> true
event.list("EventTypeA"); // -> [a1, a2]
event.off("EventTypeA");  // remove a1 and a2 event handler
event.clear();            // clear all event handler
```


## EventHandler の特徴

- window や DOM 以外にも利用できます
    - addEventListener を持つオブジェクトをターゲットに指定すると、addEventListener, removeEventListener, dispatchEvent を使用します
- [`new EventHandler(eventTypes)`](EventHandler#new-eventhandler)で取り扱うイベントタイプを明記してから使用します 
- [on](EventHandler#eventhandlerprototypeon)/[off](EventHandler#eventhandlerprototypeoff) でイベントハンドラを設定/解除できます
- [EventHandler#list](EventHandler#eventhandlerprototypelist) でイベントハンドラを列挙できます
- [EventHandler#clear](EventHandler#eventhandlerprototypeclear) でイベントハンドラを一斉に削除できます


