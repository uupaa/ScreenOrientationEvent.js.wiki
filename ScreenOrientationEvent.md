## Namespace

Entity of ScreenOrientationEvent module is located in the global.WebModule.ScreenOrientationEvent.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> ScreenOrientationEvent モジュールの実体は、global.WebModule.ScreenOrientationEvent にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.ScreenOrientationEvent でもアクセス可能になります。

## API

- [ScreenOrientationEvent.enable](#screenorientationeventenable)
    - ScreenOrientationEvent が利用可能な場合に true になります
- [ScreenOrientationEvent.on()](#screenorientationeventon)
    - 回転イベントをハンドリングする関数を登録します
- [ScreenOrientationEvent.off()](#screenorientationeventoff)
    - 回転イベントをハンドリングする関数の登録を解除します
- [ScreenOrientationEvent.end()](#screenorientationeventend)
    - 回転イベントをハンドリングする関数の登録を全て解除し、イベントハンドリングを終了します
- [ScreenOrientationEvent.orientation()](#screenorientationeventorientation)
    - 現在の回転状況を 0, 90, 180, 270 の数値で返します
- [ScreenOrientationEvent.enableLock](#screenorientationeventenablelock)
    - 画面の回転ロックが利用可能な場合に true になります
- [ScreenOrientationEvent.lock()](#screenorientationeventlock)
    - 画面の回転をロックします
- [ScreenOrientationEvent.unlock()](#screenorientationeventunlock)
    - 画面の回転ロックを解除します
- [ScreenOrientationEvent.isLocked()](#screenorientationeventislocked)
    - 画面の回転ロック中に true を返します

## ScreenOrientationEvent.enable

ScreenOrientationEvent.enable:Boolean は、ScreenOrientationEvent が利用可能な場合に true を返します。

```js
if (ScreenOrientationEvent.enable) {
    ScreenOrientationEvent.on(function(orientation, eventType) {
        console.log(orientation, eventType);
    });
}
```

## ScreenOrientationEvent.on

ScreenOrientationEvent.on(**callback**:Function):void は、回転イベントをハンドリングする関数を登録します。

**callback** は、画面回転のタイミングで callback(**orientation**:Number, **eventType**:EventTypeString):void の形でコールバックします。

**callback** は二重登録できません。既に登録されている場合は無視します。

```js
if (ScreenOrientationEvent.enable) {
    ScreenOrientationEvent.on(handleEvent);
    ScreenOrientationEvent.off(handleEvent);
}

function handleEvent(orientation, eventType) {
    console.log(orientation, eventType);
}
```

## ScreenOrientationEvent.off

ScreenOrientationEvent.off(**callback**:Function):void は、登録済みの回転イベントをハンドリングする関数を削除します。


## ScreenOrientationEvent.end

ScreenOrientationEvent.end() は、リソースを解放します。

- 回転イベントをハンドリングする関数の登録を全て解除します
- ScreenOrientationEvent.end() 実行後は ScreenOrientationEvent.on() は機能しません

```js
ScreenOrientationEvent.end();
```

## ScreenOrientationEvent.orientation

ScreenOrientationEvent.orientation():UINT16 は、現在の回転状況を 0, 90, 180, 270 の数値で返します。

- デバイスのデフォルトの向きが縦の場合は、縦持ちした状態で 0 を返し、右下方向に 90 度回転(横持ち)すると 90 を返します。
- デバイスのデフォルトの向きが横の場合は、横持ちした状態で 0 を返し、右下方向に 90 度回転(縦持ち)すると 90 を返します。

```js
if (ScreenOrientationEvent.enable) {
    console.log( ScreenOrientationEvent.orientation() ); // 0 or 90 or 180 or 270
}
```

## ScreenOrientationEvent.enableLock

ScreenOrientationEvent.enableLock:Boolean は、画面の回転ロックが利用可能な場合に true になります。

```js
if (ScreenOrientationEvent.enableLock) {
    // 画面の回転をロック可能です
}
```

## ScreenOrientationEvent.lock

ScreenOrientationEvent.lock(**orientations**:OrientationString|OrientationStringArray, **lockedCallback**:Function = null, **failedCallback**:Function = null):void は、画面の回転をロックします。

- **orientations**には、OrientationString または OrientationString の配列を指定できます。
    - **orientations** を1つだけ指定するとその方向に画面がロックされ、複数指定すると何れかの方向に画面がロックされます。
- ロック成功で **lockedCallback** を lockedCallback():void の形でコールバックします。
- ロック失敗で **failedCallback** を failedCallback():void の形でコールバックします。

| OrientationString   | ロックされる方向      |
|---------------------|-----------------------|
| portrait-primary    | 縦の正方向 (0)        |
| portrait-secondary  | 縦の逆方向 (180)      |
| landscape-primary   | 横の正方向 (90)       |
| landscape-secondary | 横の正方向 (270)      |
| portrait            | 縦方向 (0 or 180)     |
| landscape           | 横方向 (90 or 270)    |
| default             | 端末のデフォルトの方向 |

画面の回転をロックする前にフルスクリーンモードにしておく必要があります。

```js
if (ScreenOrientationEvent.enableLock) {
    if (document.fullscreenEnabled) {
        document.body.requestFullScreen();
        ScreenOrientationEvent.lock("portrait");
    }
}
```


## ScreenOrientationEvent.unlock

ScreenOrientationEvent.unlock():void は、画面の回転ロックを解除します。

```js
if (ScreenOrientationEvent.enableLock) {
    ScreenOrientationEvent.unlock();
}
```

## ScreenOrientationEvent.isLocked

ScreenOrientationEvent.isLocked():Boolean は、画面の回転ロック中なら true を返します。

```js
if (ScreenOrientationEvent.enableLock) {
    if (document.fullscreenEnabled) {
        document.body.requestFullScreen();
        ScreenOrientationEvent.lock("portrait", function() {
            if ( ScreenOrientationEvent.isLocked() ) {
                console.log("画面ロック中です");
            } else {
                console.log("画面のロックに失敗しました");
            }
        });
    }
}
```

