ScreenOrientationEvent.js は、モバイルデバイスの回転をハンドリングする手段を提供します。

- ScreenOrientationEvent.on(), off() で回転イベントをハンドリングできます
- ScreenOrientationEvent.orientation() で現在のデバイスの回転方向を取得できます


## Browser compatibility

|                       | ScreenOrientation.on | ScreenOrientation.lock |
|-----------------------|----------------------|------------------------|
| Chrome                | YES                  | YES                    |
| Chrome for Android    | YES                  | YES                    |
| Firefox for Android   | YES                  | YES                    |
| IE11 (Windows 8.1)    | YES                  | YES                    |
| Edge                  | YES                  | NO                     |
| Mobile Safari         | YES                  | NO                     |
| IE10                  | NO                   | NO                     |
| IE11 (Windows 7)      | NO                   | NO                     |
| Safari                | NO                   | NO                     |
| Android Browser       | NO                   | NO                     |

ScreenOrientationEvent.js は [ScreenOrientation API](http://caniuse.com/#search=orientation) API と window.orientation を利用して実装しています。以下はブラウザ毎の実装状況です。

|                       | ScreenOrientation API | window.orientation |
|-----------------------|-----------------------|--------------------|
| Chrome                | 38+                   | YES                |
| Chrome for Android    | 39+                   | YES                |
| Firefox for Android   | YES (prefixed)        | YES                |
| IE11 (Windows 8.1)    | YES (prefixed)        | ?                  |
| Edge                  | YES (prefixed)        | ?                  |
| Mobile Safari         | NO                    | YES                |
| IE10                  | NO                    | NO                 |
| IE11 (Windows 7)      | NO                    | ?                  |
| Safari                | NO                    | NO                 |
| Android Browser       | NO                    | NO                 |

```js
window.onload = function() {
    if (ScreenOrientationEvent.enable) {
        var currentOrientation = ScreenOrientationEvent.orientation();

        _setBodyColor(currentOrientation);

        ScreenOrientationEvent.on(function(currentOrientation, eventType) {
            console.log(currentOrientation, eventType);

            _setBodyColor(currentOrientation);
        });
    }
};

function _setBodyColor(orientation) {
    var color = "white";
    switch (orientation) {
    case   0: color = "white"; break;
    case  90: color = "red";   break;
    case 180: color = "green"; break;
    case 270: color = "blue";  break;
    }
    document.body.style.backgroundColor = color;
}

```

