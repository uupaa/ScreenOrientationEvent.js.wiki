ScreenOrientationEvent.js は、モバイルデバイスの回転と回転のロックをハンドリングする手段を提供します。

## Features

- [ScreenOrientationEvent.on](ScreenOrientationEvent#on)(), [off](ScreenOrientationEvent#off)() で回転イベントをハンドリングできます
- [ScreenOrientationEvent.orientation](ScreenOrientationEvent#orientation)() で現在のデバイスの回転方向を取得できます
- [ScreenOrientationEvent.lock](ScreenOrientationEvent#lock)(), [unlock](ScreenOrientationEvent#unlock)() で回転のロックとアンロックを行えます

## Browser compatibility

|                       | ScreenOrientation.on | ScreenOrientation.lock |
|-----------------------|----------------------|------------------------|
| Chrome                | :o:                  | :o:                    |
| Chrome for Android    | :o:                  | :o:                    |
| Firefox for Android   | :o:                  | :o:                    |
| Edge                  | :o:                  | :o:                    |
| Mobile Safari         | :o:                  | :x:                    |
| IE10                  | :x:                  | :x:                    |
| IE11 (Windows 8.1)    | :x:                  | :x:                    |
| IE11 (Windows 7)      | :x:                  | :x:                    |
| Safari                | :x:                  | :x:                    |
| Android Browser       | :x:                  | :x:                    |

ScreenOrientationEvent.js は [ScreenOrientation API](http://caniuse.com/#search=orientation) API と window.orientation を利用して実装しています。以下はブラウザ毎の実装状況です。

|                       | ScreenOrientation API | window.orientation | W3C Spec    |
|-----------------------|-----------------------|--------------------|-------------|
| Chrome                | 38+                   | :o:                | [NEW SPEC](https://w3c.github.io/screen-orientation/) |
| Chrome for Android    | 39+                   | :o:                | [NEW SPEC](https://w3c.github.io/screen-orientation/) |
| Firefox for Android   | :o: (prefixed)        | :o:                | [NEW SPEC](https://w3c.github.io/screen-orientation/) |
| Edge                  | :o: (prefixed)        | ?                  | [NEW SPEC](https://w3c.github.io/screen-orientation/) |
| Mobile Safari         | :x:                   | :o:                |             |
| IE10                  | :x:                   | :x:                |             |
| IE11 (Windows 8.1)    | :o: (prefixed)        | :x:                | [OLD SPEC](https://www.w3.org/TR/2012/WD-screen-orientation-20121206/) |
| IE11 (Windows 7)      | :x:                   | :x:                |             |
| Safari                | :x:                   | :x:                |             |
| Android Browser       | :x:                   | :x:                |             |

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

