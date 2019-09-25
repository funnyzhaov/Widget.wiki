
#### API

> 2.0.0说明：移除3个API，修改1个API方法，其他均保持不变

移除API
```java
//开启性能监控配置
public FloatingBoxManager openPerformance(Application application);

//创建盒子
public void createFloatingView(Activity baseActivity)

//显示盒子
public void showFloatingView(Activity activity)

```
修改API
```java
//旧API
public void startInitScene(Context context)
//新API
public void install(Context context,Application application);
```
> 1.6.5新增API

```java
@Deprecated
/**
 * 开启性能监控
 */
public FloatingBoxManager openPerformance(Application application);
```

> 1.6.1新增API

```java
    /**
     * 添加场景
     * @param key 场景名称
     * @param isDefaultScene 是否为默认场景
     * @param url 场景多url
     * @return
     */ 
public FloatingBoxManager addScenesUrl(String key,boolean isDefaultScene,String... url)
```

```java

    /**
     * 添加场景
     * @param key 场景名称
     * @param isDefaultScene 是否为默认场景
     * @param cachedHeaderFiledName 缓存Header变量名
     * @param supportEffectName 支持作用名称
     * @param headerKey 单个请求头参数
     * @param headerValue 单个请求头值
     * @param url 场景多url
     * @return
     */	
public FloatingBoxManager addScenesUrl(String key,boolean isDefaultScene,String cachedHeaderFiledName, String supportEffectName,String headerKey,String headerValue,String... url)
```

```java

    /**
     * 添加场景
     * @param key 场景名称
     * @param isDefaultScene 是否为默认场景
     * @param cachedHeaderFiledName 缓存Header变量名
     * @param supportEffectName 支持作用名称
     * @param headers 请求头
     * @param url 场景多url
     * @return
     */	
public FloatingBoxManager addScenesUrl(String key,boolean isDefaultScene,String cachedHeaderFiledName,String supportEffectName,
 List<HeaderModel> headers,String... url)
```





> 1.6.0 请求头场景API

添加包含生效请求头的场景

```java
    /**
     * 添加包含生效请求头的场景
     * @param key 场景名称
     * @param cachedHeaderFiledName 缓存Header变量名
     * @param supportEffectName 支持作用名称
     * @param headers 请求头
     * @param url 场景多url
     * @return
     */ 
public FloatingBoxManager addScene(String key,String cachedHeaderFiledName,String supportEffectName,List<HeaderModel> headers,String... url)
```

添加包含生效请求头的场景

```java
    /**
     * 添加包含生效请求头的场景
     * @param key 场景名称
     * @param cachedHeaderFiledName 缓存Header变量名
     * @param supportEffectName 支持作用名称
     * @param headerKey 单个请求头参数
     * @param headerValue 单个请求头值
     * @param url 场景多url
     * @return
     */
public FloatingBoxManager addScene(String key,String cachedHeaderFiledName,String supportEffectName,String headerKey,String headerValue,String... url)
```

添加渠道信息

```java
/**
 * 添加渠道信息
 * @param name
 * @return
 */
public FloatingBoxManager addChannelName(String name)
```



> 1.0.0 基础API

设置场景个数与修改的变量名  

```java
/**
 * @param managerClassName 管理url的类全名
 * @param count            场景个数
 * @param filedName        每一个场景下 不同作用的变量名
 */
public FloatingBoxManager setSceneCount(@NonNull String managerClassName, int count, String... filedName)
```

设置缓存url类的信息

```java
/**
 * @param cachedUrlClass     二次缓存url的类
 * @param cachedUrlFiledName 二次缓存url的变量名
 * @return
 */
public FloatingBoxManager setCachedUrlClass(String cachedUrlClass, String cachedUrlFiledName) 
```

设置场景key--多个作用的url

```java
/**
 * @param key 场景名
 * @param url url...
 */
public FloatingBoxManager addScenesUrl(String key, String... url)
```

开启配置

```java
@Deprecated
public void startInitScene(Context context)
```

创建盒子

```java
@Deprecated
/**
 * @param baseActivity Activity
 */
public void createFloatingView(Activity baseActivity)
```

显示盒子

```java
@Deprecated
public void showFloatingView(Activity activity)
```

添加埋点事件

```java
/**
 *@param eventName 事件名称
 *@param info 事件信息
 */
public void addAysInfo(String eventName,String info)
```
