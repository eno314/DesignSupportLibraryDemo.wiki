# [FloatingActionButton](http://developer.android.com/reference/android/support/design/widget/FloatingActionButton.html)

通常のButtonと同じ感じで使える

```xml
<android.support.design.widget.FloatingActionButton
    android:id="@+id/floating_action_button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="bottom|end"
    android:layout_margin="16dp"
    android:src="@drawable/ic_action_forward"
    app:backgroundTint="@android:color/holo_blue_light"
    app:fabSize="normal" />
```

* src
    * ボタンの中の画像を指定できる 
* backgroundTint
    * ボタンの背景色を指定
* fabSize
    * ボタンの大きさを指定。miniかnormalを指定できる

Androidのバージョンが4.1以下だと、何故かボタンが四角になる。。。
→ `app:borderWidth="0dp"` の属性を追加したら治った

![floating_action_button_4_2.png](https://qiita-image-store.s3.amazonaws.com/0/58100/13b6ea3f-8742-ad17-6405-5be1f933a23d.png)