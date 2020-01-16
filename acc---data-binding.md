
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
<layout xmlns:android="">
    <data>
        <variable
             name="myData"
             type="com.example.Activity"/>
    </data>
    ...
</layout>
```
