# [Snackbar](http://developer.android.com/reference/android/support/design/widget/Snackbar.html)
これも直感的に使える作りになってる

Snackbarを出したいタイミングで以下のような記述を書くだけ

```java
Snackbar.make(parentView, "message", Snackbar.LENGTH_LONG)
        .setAction("OK", new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // アクションボタンクリック時の処理
                Log.d("AAAAA", "click snackbar action");
            }
        })
        .show();
```

ACTIONに設定する文字は、必ず大文字になってしまう
LENGTH_SHORTは結構短いので、Actionを指定する場合はLENGTH_LONGの方が良さそう