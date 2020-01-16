
## 1) build.gradle (Module:app)
```kotlin

apply plugin: 'kotlin-kapt'

android {
    ...
    dataBinding {
        enabled = true
    }
}
```


## 2) xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto">
    <data>
        <variable
                name="myData"
                type="com.example.todo.MainActivity" />
    </data>
    <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent">
        <TextView
                android:text="@{myData.nameReult}"
                android:layout_width="wrap_content"
                android:layout_height="match_parent"/>
        <Button
                android:text="@{myData::onButtonClick}"
                android:layout_width="wrap_content"
                android:layout_height="match_parent"/>
    </RelativeLayout>

</layout>
```
