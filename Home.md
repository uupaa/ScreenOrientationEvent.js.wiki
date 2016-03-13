ScreenOrientationEvent.js は、モバイルデバイスの回転をハンドリングする手段を提供します。

- ScreenOrientationEvent.on(), off() で回転イベントをハンドリングできます
- ScreenOrientationEvent.orientation() で現在のデバイスの回転方向を取得できます


## Browser compatibility

|                       | ScreenOrientation.on | ScreenOrientation.lock |
|-----------------------|----------------------|------------------------|
| Chrome                | :o:                  | :o:                    |
| Chrome for Android    | :o:                  | :o:                    |
| Firefox for Android   | :o:                  | :o:                    |
| IE11 (Windows 8.1)    | :o:                  | :o:                    |
| Edge                  | :o:                  | :o:                    |
| Mobile Safari         | :o:                  | :x:                    |
| IE10                  | :x:                  | :x:                    |
| IE11 (Windows 7)      | :x:                  | :x:                    |
| Safari                | :x:                  | :x:                    |
| Android Browser       | :x:                  | :x:                    |

ScreenOrientationEvent.js は [ScreenOrientation API](http://caniuse.com/#search=orientation) API と window.orientation を利用して実装しています。以下はブラウザ毎の実装状況です。

|                       | ScreenOrientation API | window.orientation |
|-----------------------|-----------------------|--------------------|
| Chrome                | 38+                   | :o:                |
| Chrome for Android    | 39+                   | :o:                |
| Firefox for Android   | :o: (prefixed)        | :o:                |
| IE11 (Windows 8.1)    | :o: (prefixed)        | ?                  |
| Edge                  | :o: (prefixed)        | ?                  |
| Mobile Safari         | :x:                   | :o:                |
| IE10                  | :x:                   | :x:                |
| IE11 (Windows 7)      | :x:                   | ?                  |
| Safari                | :x:                   | :x:                |
| Android Browser       | :x:                   | :x:                |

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

