http://developer.android.com/intl/zh-cn/guide/topics/manifest/activity-alias-element.html
语法：

    <activity-alias android:enabled=["true" | "false"]
                android:exported=["true" | "false"]
                android:icon="drawable resource"
                android:label="string resource"
                android:name="string"
                android:permission="string"
                android:targetActivity="string" >
    . . .
    </activity-alias>

介绍
属性中targetActivity对于的别名，在清单文件中，targetActivity必须和alias Activity在同一个Application中，而且必须在alias Activity声明之前声明。
alias Activity 对于Target Activity 来说是一个独立的实体，它可以设置自己的Intent过滤器来决定哪个intent可以激活target Activity，而不是target Activity 自己的intent 过滤器。例如，alias的intent过滤器可以指定"android.intent.action.MAIN" 和"android.intent.category.LAUNCHER"标记来让把它添加到application启动器中,尽管Target Activity并没有Intent过滤器来设置这些标记。
除了target Activity以为，<activity-alias>的属性也是<activity>属性的一个子集，对于属于子集的属性，target Activity设置的值无法影响alias Activity，但是对于不属于子集的属性，target Activity设置的属性同样也适用于alias Activity。
