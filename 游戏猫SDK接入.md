# 游戏猫SDK接入

*   [开始的准备工作](#开始的准备工作)
*   [引入游戏猫sdk库](#引入游戏猫sdk库)
*   [配置AndroidManifest.xml](#配置AndroidManifestxml)
*   [在代码中接入SDK](#在代码中接入SDK)
*   [环境切换](#环境切换)
*   [账号登陆](#账号登陆)
*   [支付订单](#支付订单)
*   [用户中心](#用户中心)
*   [用户退出登录](#用户退出登录)

	

## <a name="开始的准备工作"></a>开始的准备工作
	

### <a name="引入游戏猫sdk库"></a>引入游戏猫sdk库

//Eclipse 引入：

1.引入gamecatsdk库：File -> Import -> Android -> Existing Android Code Into WorkspaceNext -> Browser ->
 ->选择gamecatsdk工程目录，finish即可；

2.依赖gamecatsdk库： 选择需要依赖gamecatsdk库的项目 ->  右键单击 -> Properties -> Android
 -> 下方的Library栏，单击Add，添加之前gamecatsdk库项目即可。

3.请把linkea_arug.data复制到assets目录下(联调和测试的文件不同，请记住在上线前把秘钥替换掉)
（打开我们提供的demo可直接open指向GameCat_SDKDemo，即可关联导入进行编译）

//android studio 项目导入 eclipse:

手工改,

1.在eclipse 上新建一个空的项目;

2.点击android studio 中的android 视图,
        a.替换as 中的AndroidManifest.xml -> eclipse 中的AndroidManifest.xml;
        b.替换as 中java 目录下源文件 -> eclipse 中的src 目录下的源文件;
        c.替换as 中res 目录下资源文件 -> eclipse 中的res 目录下;
        d.copy as中jniLibs 中的目录 -> eclipse 中的libs 目录下;
        e.copy as中assets 中的目录 -> eclipse 中的assets 目录下;

3.alt + enter, 选择sdk api 版本;

4.eclipse 右键 -> android tools -> fix ,eclipse -> project -> clean project即可
	
### <a name="配置AndroidManifestxml"></a>配置AndroidManifest.xml

配置权限

<pre><span class="CodeRay">    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.READ_PHONE_STATE</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.INTERNET</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.ACCESS_WIFI_STATE</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.CHANGE_WIFI_STATE</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.ACCESS_NETWORK_STATE</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.CHANGE_NETWORK_STATE</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.ACCESS_FINE_LOCATION</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.ACCESS_COARSE_LOCATION</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.WRITE_EXTERNAL_STORAGE</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.RECEIVE_BOOT_COMPLETED</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.SYSTEM_ALERT_WINDOW</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.DOWNLOAD_WITHOUT_NOTIFICATION</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.MODIFY_AUDIO_SETTINGS</span><span class="delimiter">&quot;</span></span><span class="tag">/&gt;</span>
     <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.READ_SETTINGS</span><span class="delimiter">&quot;</span></span><span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.WRITE_SETTINGS</span><span class="delimiter">&quot;</span></span><span class="tag">/&gt;</span>
    <span class="tag">&lt;uses-permission</span> <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">android.permission.READ_EXTERNAL_STORAGE</span><span class="delimiter">&quot;</span></span><span class="tag">/&gt;</span></span>
</pre>

配置Activity

<pre>
<span class="CodeRay"><span class="comment">&lt;!--游戏的activity声明--&gt;</span>

    <span class="tag">&lt;activity</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">com.gamecat.pay.action.activity.GameCatActivity</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:configChanges</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">orientation|keyboardHidden|navigation</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:exported</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">false</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:theme=</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">@android:style/Theme.Translucent</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:screenOrientation</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">behind</span><span class="delimiter">&quot;</span></span> <span class="tag">&gt;</span>
        <span class="tag">&lt;/activity&gt;</span>
    <span class="tag">&lt;activity</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">com.gamecat.sdk.PayActivity</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:configChanges</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">orientation|keyboardHidden|navigation</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:exported</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">false</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:theme=</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">@android:style/Theme.Translucent</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:screenOrientation</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">behind</span><span class="delimiter">&quot;</span></span> <span class="tag">&gt;</span>
        <span class="tag">&lt;/activity&gt;</span>

    <span class="tag">&lt;activity</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">com.alipay.sdk.app.H5PayActivity</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:configChanges</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">orientation|keyboardHidden|navigation</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:exported</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">false</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:screenOrientation</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">behind</span><span class="delimiter">&quot;</span></span> <span class="tag">&gt;</span>
        <span class="tag">&lt;/activity&gt;</span>

        <span class="tag">&lt;activity</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">com.alipay.sdk.auth.AuthActivity</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:configChanges</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">orientation|keyboardHidden|navigation</span><span class="delimiter">&quot;</span></span> 

            <span class="attribute-name">android:exported</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">false</span><span class="delimiter">&quot;</span></span> 
            <span class="attribute-name">android:screenOrientation</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">behind</span><span class="delimiter">&quot;</span></span> <span class="tag">&gt;</span>
        <span class="tag">&lt;/activity&gt;</span>

</span>

配置平台的GameCatAppKey（应用ID）和GameCatChlId（渠道号） （我们会提供）

     <span class="tag">&lt;meta-data</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">GameCatAppKey</span><span class="delimiter">&quot;</span></span>  
            <span class="attribute-name">android:value</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">我们提供</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>        
</span>
     <span class="tag">&lt;meta-data</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">GameCatChlId</span><span class="delimiter">&quot;</span></span>  
            <span class="attribute-name">android:value</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">我们提供</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>        
</span></span>

配置平台的数据统计（我们会提供）

<span class="tag">&lt;meta-data</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">com.alibaba.app.appkey</span><span class="delimiter">&quot;</span></span>  
            <span class="attribute-name">android:value</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">我们提供</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>        
</span>
     <span class="tag">&lt;meta-data</span>
            <span class="attribute-name">android:name</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">com.alibaba.app.appsecret</span><span class="delimiter">&quot;</span></span>  
            <span class="attribute-name">android:value</span>=<span class="string"><span class="delimiter">&quot;</span><span class="content">我们提供</span><span class="delimiter">&quot;</span></span> <span class="tag">/&gt;</span>      
            <span class="tag">&lt;meta-data</span>

</span>
</pre>



## <a name="在代码中接入SDK"></a>在代码中接入SDK

### <a name="在代码中接入SDK"></a>环境切换

方法：GameCatSDK.setEnvironment(Activity activity,int environment,String aesKey)
_初始化时必须调用方法_

| 参数 | 类型  | 说明 | 备注 |
|-------|------|------|------|
| activity| Activity | 游戏的活动中的activity |  | 
|  environment | int  | 需要设置的环境   | （0代表联调环境，1代表正式环境）   |
|  aesKey | String  | 数据传输加密的秘钥  |  需要我们提供  |

例子

GameCatSDK.setEnvironment(activity,0,"Ijh2OU4XH9Ydq7ap4x1Pow==");

### <a name="账号登陆"></a>账号登陆

 _需要登陆的时候调用这个方法（参数全部必填）_

方法：GameCatSDK.Login(Activity activity ,String gameId ,final GameCatSDKListener listener);

| 参数 | 类型 | 说明 | 备注 |
|------|-------|-------|--------|
| activity | Activity | 游戏的活动中的activity | |
| gameId  | String | 游戏的id | 我们平台分配的游戏id  |
| listener  | GameCatSDKListener| 监听 | 成功会回调 |

返回值

| 登录成功返回值  | 说明  | 备注  |
|--------------|-------|--------|
| openId | 成功时的用户的唯一标识  | |
| token | 鉴别用户是否成功登陆的秘钥 | |
| userName | 用户的昵称  |  |

|  登录失败返回值 | 说明 | 备注 |
|--------------|-----|------|
| string|失败时返回错误原因| |


例子

    GameCatSDK.Login(activity,gameId,new GameCatSDKListener() {
                    @Override
                    public void onSuccess(JSONObject message) {
                        try {
	                         //取得用户的唯一标识进行游戏的登陆
                            String openId= message.getString("openId");
                            //秘钥
                            String token=message.getString("token");
                            //用户的昵称
                            String userName=message.getString("userName");

                        } catch (JSONException e) {
                            e.printStackTrace();
                        }
                        listener.setText(message+"");

                    }

                    @Override
                    public void onFail(String message) {
                        listener.setText(message+"");
                    }
                });

	

### <a name="支付订单"></a>支付订单

方法：支付的时候调用这个方法（参数全部必填）

    GameCatSDK.Order(Activity activity,double amount, String cpDiscript, String codeNo, String notifyUrl,String extend,final GameCatSDKListener listener)

|  参数  |  类型 |  说明  |  备注  |
|------------|-----------|---------------------|-----|
| activity   |  Activity |  当前活动的activity  |      |
| amount     |     double      | 金额    |  最高限额为99万，最低为1，必须为整数。（测试时可输入0.1,如果在支付环节使用喵点支付，可以提供手机号让我们充值）    
|	cpDiscript | String | 产品介绍 |  |
|	codeNo  |  String  | 订单编号 | 用于对账跟发货凭证（必须唯一）  |
|	notifyUrl  | String | 发货回调地址 | 通知游戏端发货的地址 |
|	extend | String | 游戏方的透传参数 | 传进什么我们都会按原数据返回，（建议用jsonString） |
|   listener   |   GameCatSDKListener |  订单回调监听  | 成功失败都会回调codeNo，成功支付会服务器通知 |

    注意：游戏和我们平台的对单是通过codeNo，所以请确保订单号唯一性。
###例子
     GameCatSDK.Order(activity,0.1,  "倚天剑", "123456", "http://               mock.youximao.cn/mockjsdata/11/sdk/notify","这是1区张无忌的订单",new GameCatSDKListener() {
                    @Override
                    public void onSuccess(JSONObject message) {
                      json形式回调codeNo
                    }

                    @Override
                    public void onFail(String message) {
                         jsonString形式回调codeNo
                    }
                });
       
	

### <a name="用户中心"></a>用户中心

  _用户中心的时候调用这个方法（参数全部必填）_

     GameCatSDK.UserCenter(Activity activity,final GameCatSDKListener listener);

| 参数 | 类型 | 说明 | 备注 |
|-----|------|-----|------|
| activity| Activity|游戏的活动中的activity| |
| listener| GameCatSDKListener| 监听| 成功会回调 |

例子

          GameCatSDK.UserCenter(activity,new GameCatSDKListener() {
          
                    @Override
                    public void onSuccess(JSONObject message) {

                    }

                    @Override
                    public void onFail(String message) {

                    }
                });         

	

### <a name="用户退出登录"></a>用户退出登录

   _用户因在操作过程中token失效或被系统拉黑名单操作回调，此方法游戏需要作退出到登录界面（参数全部必填，建议在初始化后就作出监听）_

		GameCatSDK.sdkCancelListener(final GameCatSDKListener listener);
		
|参数  |说明    |备注  |      |
|-----|-------|------|------|
|listener |GameCatSDKListener |监听|成功会回调|

例子

     GameCatSDK.sdkCancelListener(new GameCatSDKListener() {
            @Override
            public void onSuccess(final JSONObject message) {

                //请在这里做退出到登录界面的操作
            }

            @Override
            public void onFail(String message) {

            }
        });




更多数据请看demo或咨询技术支持