
#### API
> 2.1.3-2.1.5 

说明：1.当前只支持添加一个特殊场景，需要添加监听接口来自行处理后续逻辑 2.当网络切换不生效时，支持开发者自行处理

日志：添加网络新场景动态化，可修改所有域名；本地化存储场景信息；删除无用代码
新增 1个API，修改1个API,移除1个API

**新增** 
```java
    /**
     * 添加场景下URl的作用名称
     * @param name 与添加的url一一对应
     * @return
     */
     addScenesUrlEffectName(String... name);
```
**移除**
```java
 addScenesUrlSupportHeaders(String key,boolean isDefaultScene,String cachedHeaderFiledName,String supportEffectName,
                                           List<HeaderModel> headers,String... url)
```
**修改**
```java
    /**
     * 添加特殊作用支持的场景
     * @param key 场景名
     * @param supportEffectName 特殊作用名
     * @param url url...
     * @return
     */
addScenesUrlSupportKv(String key,String supportEffectName,String... url)

//需要调用此方法注册监听
.setChangeUrlInitListener(new FloatingBoxManager.ChangeUrlInitListener() {
                    @Override
                    public void onRestartInit(SceneModel sceneModel) {
                     //切换网络场景回调，返回场景信息，若hock不生效，可单独处理网络切换
                    }

                    @Override
                    public void onSpecialSceneOpen(boolean open) {
                     //特殊场景回调 打开或关闭
                       
                    }
                })

```


> 2.1.1

 fix 缓存jar包问题，API与2.1.0相同

> 2.1.0 

修改addScenesUrl()重载的其他方法，只保留2个重载简单方法；特殊场景支持方法名更新；其余保持不变

最新全部API,方法前无返回值均为链式调用方法：A.a().b()...

```java
    
    //执行初始化
    void install(Context context,Application application);

    /**
     * @param managerClassName 管理url的类全名
     * @param count            场景个数
     * @param filedName        每一个场景下 不同作用的变量名
     */
    setSceneCount(@NonNull String managerClassName, int count, String... filedName)

    /**
     * 添加渠道信息
     * @param name
     * @return
     */
    addChannelName(String name)

    /**
     * @param eventName 事件名称
     * @param info 事件信息
     */
    void addAysInfo(String eventName,String info)

    /**
     * 添加场景
     * @param key 场景名称
     * @param url 场景多url
     * @return
     */ 
     addScenesUrl(String key,String... url)

    /**
     * 添加场景
     * @param key 场景名称
     * @param isDefaultScene 是否为默认场景
     * @param url 场景多url
     * @return
     */ 

     addScenesUrl(String key,boolean isDefaultScene,String... url)

    /**
     * 添加网络环境特殊场景（支持追加请求头）单个Header
     * @param key 场景名称
     * @param isDefaultScene 是否为默认场景
     * @param cachedHeaderFiledName 缓存Header变量名
     * @param supportEffectName 支持作用名称
     * @param headerKey 单个请求头参数
     * @param headerValue 单个请求头值
     * @param url 场景多url
     * @return
     */	

     addScenesUrlSupportKv(String key,boolean isDefaultScene,String cachedHeaderFiledName,
                                           String supportEffectName,String headerKey,String headerValue,String... url)

    /**
     * 添加网络环境特殊场景（支持追加请求头）多个Header
     * @param key 场景名称
     * @param isDefaultScene 是否为默认场景
     * @param cachedHeaderFiledName 缓存Header变量名
     * @param supportEffectName 支持作用名称
     * @param headers 请求头
     * @param url 场景多url
     * @return
     */	

     addScenesUrlSupportHeaders(String key,boolean isDefaultScene,String cachedHeaderFiledName,String supportEffectName,
                                           List<HeaderModel> headers,String... url)
```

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
