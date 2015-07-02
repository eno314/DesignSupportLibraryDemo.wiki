# [TextInputLayout](http://developer.android.com/reference/android/support/design/widget/TextInputLayout.html)
下記のようにTextInputLayoutの中にEditTextを書いてあげると、  
EditTextにフォーカスが当たった際にhintの属性に指定したテキストが、EditTextの上部にラベルとして表示される

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <android.support.design.widget.TextInputLayout
        android:id="@+id/text_input_layout_1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="16dp"
        app:errorEnabled="false">

        <EditText
            android:id="@+id/text_input_layout_edit_text_1"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="HINT 1" />

    </android.support.design.widget.TextInputLayout>

    <android.support.design.widget.TextInputLayout
        android:id="@+id/text_input_layout_2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="16dp"
        app:errorEnabled="true">

        <EditText
            android:id="@+id/text_input_layout_edit_text_2"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="HINT 2" />

    </android.support.design.widget.TextInputLayout>

</LinearLayout>
```

エラーの表示も簡単に実装できる

```java
final TextInputLayout textInputLayout1 = (TextInputLayout) findViewById(R.id.text_input_layout_1);
textInputLayout1.setError("ERROR 1");
```

この時、`app:errorEnabled` に true を指定していると、EditTextの下部に予めエラー表示分のマージンをとってくれる  
false を指定した場合は、エラー表示時にレイアウトを調整してくれる

エラーメッセージを消す場合は、`setError(null)`で行う  
ただ、これだけだとレイアウトの調整をしてくれない  
エラーメッセージ分のレイアウトを詰める場合は`setErrorEnabled(false)`を呼ぶ必要あり