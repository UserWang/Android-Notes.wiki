
语法：

     <intent-filter android:icon="drawable resource"
                    android:label="string resource"
                    android:priority="integer" >
       . . .
    </intent-filter>

包含于：

    <activity> 
    <activity-alias> 
    <service> 
    <receiver>

必须包含：

    <action>

可以包含：

    <category> 
    <data>

描述：

指定activity、service或broadcast receiver可以响应的Intent类型。一个IntentFilter声明了它所在组件的能力，比如一个activity或service可以做什么，或者说一个广播接收者可以接收什么类型的广播等。它可以在启动一个组件来接收意图的时候过滤掉不相关的组件。
应用的核心组件（其 Activity、服务和广播接收器）由 Intent 激活。Intent 是一系列用于描述所需操作的信息（Intent 对象），其中包括要执行操作的数据、应执行操作的组件类别以及其他相关说明。 Android 会找到合适的组件来响应 Intent，根据需要启动组件的新实例，并将其传递到 Intent 对象。

组件将通过“Intent Filter”公布其功能，即它们可响应的 Intent 类型。 由于 Android 系统在启动某组件之前必须了解该组件可以处理哪些 Intent，因此 Intent 过滤器在清单文件中被指定为 <intent-filter> 元素。 一个组件可能有任意数量的过滤器，其中每个过滤器描述一种不同的功能。

显式命名目标组件的 Intent 将激活该组件；过滤器不起作用。但是，不按名称指定目标的 Intent 只有在能够通过组件的一个过滤器时才可激活该组件。

有关如何根据 Intent 过滤器测试 Intent 对象的信息，请参阅单独的文档 [Intent 和 Intent 过滤器](http://developer.android.com/intl/zh-cn/guide/components/intents-filters.html)。

属性：

    android:icon
    android:label
    android:priority

官方文档：http://developer.android.com/intl/zh-cn/guide/topics/manifest/intent-filter-element.html