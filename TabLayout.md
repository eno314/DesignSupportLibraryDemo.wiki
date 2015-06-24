# [TabLayout](http://developer.android.com/reference/android/support/design/widget/TabLayout.html)

タブを使ったレイアウトを簡単に作れる

## レイアウトファイルの作成
サンプルではfragmentの中で使ってみた

```fragment_tab_layout.xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <android.support.design.widget.TabLayout
        android:id="@+id/tab_layout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:tabMode="scrollable" />

    <TextView
        android:id="@+id/tab_layout_text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center" />

</LinearLayout>
```

* tabMode
    * scrollable : タブが画面を超えるとスクロールする
    * fixed : タブが画面内に収まるように横幅を自動で調整してくれる

## Fragmentの実装
```TabLayoutFragment.java
public class TabLayoutFragment extends Fragment {

    ...

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        final View view = inflater.inflate(R.layout.fragment_tab_layout, container, false);

        final TextView textView = (TextView) view.findViewById(R.id.tab_layout_text);

        final TabLayout tabLayout = (TabLayout) view.findViewById(R.id.tab_layout);
        tabLayout.addTab(tabLayout.newTab().setText("Tab 1"));
        tabLayout.addTab(tabLayout.newTab().setText("Tab 2"));
        tabLayout.addTab(tabLayout.newTab().setText("Tab 3"));

        textView.setText(tabLayout.getTabAt(0).getText());

        tabLayout.setOnTabSelectedListener(new TabLayout.OnTabSelectedListener() {
            @Override
            public void onTabSelected(TabLayout.Tab tab) {
                // タブをタップした時に呼ばれる
                textView.setText(tab.getText());
            }

            @Override
            public void onTabUnselected(TabLayout.Tab tab) {
                // 選択中だったタブが別のタブに切り替わった時呼ばれる
                // 引数で渡されるのは選択中だったタブ
            }

            @Override
            public void onTabReselected(TabLayout.Tab tab) {
                // 選択されているタブをタップした時に呼ばれる
            }
        });

        return view;
    }

    ...

}
```

## ViewPagerを使いたい場合
viewPagerを使いたい場合は、通常通りViewPagerを使う準備をして、

`tabLayout.setupWithViewPager(viewPager);`

を呼ぶだけ