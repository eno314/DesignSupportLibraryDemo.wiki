# [NavigationView](http://developer.android.com/reference/android/support/design/widget/NavigationView.html)

NavigationDrawerのメニューを簡単に実装できるView

動的にナビゲーションのメニューを増減させたい場合は面倒そうなので、
その場合は今までどおりListView使って実装するのが良さそう

## activityのレイアウト
```activity_main.xml
<android.support.v4.widget.DrawerLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true">

    <FrameLayout
        android:id="@+id/main_content"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

    <android.support.design.widget.NavigationView
        android:id="@+id/main_navigation"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_gravity="start"
        app:headerLayout="@layout/layout_main_navigation_header"
        app:menu="@menu/menu_main_drawer" />

</android.support.v4.widget.DrawerLayout>
```

* headerLayout
    * ナビゲーションのヘッダーを外部レイアウトで指定
* menu
    * ナビゲーションの各項目をmenuで指定

## ナビゲーション用のメニュー
ActionBar等のメニューと同様

```menu_main_drawer.xml
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <group android:checkableBehavior="single">
        <item
            android:id="@+id/group_navigation_item_1"
            android:checked="true"
            android:icon="@drawable/ic_action_forward"
            android:title="navigation_item_1" />
        <item
            android:id="@+id/group_navigation_item_2"
            android:icon="@drawable/ic_action_forward"
            android:title="navigation_item_2" />
    </group>
</menu>
```

## ナビゲーションのヘッダーのレイアウト
とりあえず簡単に

```layout_main_navigation_header.xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="200dp"
    android:background="#FF0000">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="main_navigation_header"
        android:layout_gravity="center"/>

</FrameLayout>
```

## Activityの実装
```MainActivity.java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        final NavigationView navigationView = (NavigationView) findViewById(R.id.main_navigation);
        
        // ナビゲーションメニューのクリックリスナー登録
        navigationView.setNavigationItemSelectedListener(
                new NavigationView.OnNavigationItemSelectedListener() {
            @Override
            public boolean onNavigationItemSelected(MenuItem menuItem) {
                menuItem.setChecked(true);

                final int itemId = menuItem.getItemId();

                if (itemId == R.id.group_navigation_item_1) {
                    Log.d("AAAAA", "group_navigation_item_1");
                    return true;
                }

                if (itemId == R.id.group_navigation_item_2) {
                    Log.d("AAAAA", "group_navigation_item_2");
                    return true;
                }

                return false;
            }
        });
    }
}
```