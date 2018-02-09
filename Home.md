## 一、 基本接入  
商业化的代码网址为[CommercializeSDK.git](http://10.8.0.1/gitlab/mutour/CommercializeSDK.git)，其中包括基础广告，SVIP，应用通用的lib包等。其中广告核心代码包为[commercialize_base](http://10.8.0.1/gitlab/mutour/CommercializeSDK/tree/master/commercialize_base)。
商业化广告配置文件为CommercializeSDK和CommercializeConfig。
CommercializeSDK是一个单例的初始化类，广告的初始化基本由此类实现。
CommercializeConfig是一个保存默认参数的类，广告的基础信息通过此类由各个应用写入。
常见参数有：
- batkey
- umengkey
- funid
- batUnitid

AdManager

## 二、应用内接入  
应用内广告分为两种，全屏广告跟native广告。广告的请求跟销毁由AdProvider 负责，策略由InappStrategyBean记录。InappAdManager 根据策略判断广告是否可请求或展示。
#### 策略
InappStrategyBean负责策略的记录。主要相关的变量有：
- adSwitch：广告开关，0关1开；默认0
- adStyle：广告样式；字符串，填写数字或字母，例 ad3（支持逗号／冒号 ／下划线）
- adFlowPosition: 广告位置，信息流广告需配置；字符串，填写数字或字母，例mid1（支持逗号／冒号 ／下划线）
- adTrigger：广告触发时机，有广告有多个触发时机，通过此来调配展示情况；与策略后台约定好的字符串，填写数字或者字母，例save1（支持逗号／冒号 ／下划线）
- adTriggerType：广告点击形式，如按钮可点或全屏可点，详见AdTouchType；字符串，填写数字或者字母，例icon（支持逗号／冒号 ／下划线）
- adIntervalTimeMillis：广告间隔，单位分钟；字符串，支持逗号／冒号 ／下划线
- adMax：当日广告展示次数上限；字符串，支持逗号／冒号 ／下划线
- adIds：batmobi广告位id；类似11072_06927，支持逗号／冒号 ／下划线
- adDelayTimeMillis：广告延时时间，新用户延迟时间内不展示广告，单位为分钟，支持逗号／冒号 ／下划线
- adMaskType：屏蔽用户，不展示广告的情况：详见ShowAdMask

###### 判断是否请求的方法：
```
    //获取策略配置
    InappStrategyBean.InappStrategyConfig config = InappAdManager.getInstance().getStrategyConfig(funId);
    //判断是否满足请求条件
    if (!InappAdManager.getInstance().needRequest(funId, unitId, sceneName, suffix, config)) {
        return;
    }
    //根绝策略获取广告位id
    unitId = config.getAdUnitId(index, unitId);

    AdProvider(@NonNull String sceneName, @NonNull String unitId, int funId)
```
###### 判断是否展示的方法：
```
//判断触发条件是否满足
InappStrategyBean.InappStrategyConfig strategyConfig = InappAdManager.getInstance().getStrategyConfig(funId);
if(strategyConfig != null && adTriggerType != -1 && !strategyConfig.meetAdTrigger(adTriggerType)) {
    return;
}
```
### 广告  
广告的加载由AdProvider完成，具体操作为：
```
    AdManager.AdRequest adRequest = new AdManager.AdRequest();
    adRequest.setSceneName(sceneName)
            .addXXXXBannerAd(context, adWidth, adHeight)
            .addXXXXNativeAd(context)
            .addXXXXInterstitialAd(context)
            .setSuffix(suffix)
            .setFunId(funId)
            .setBatmobiUnitId(unitAd);
            .setOnAdListener(new AdProvider.OnAdListener() {
            @Override
            public void onAdLoadFinish(String cacheKey) {
                //广告加载完成
            }

            @Override
            public void onAdLoadFailure(String err) {
                //广告加载失败
            }

            @Override
            public void onAdClicked(String cacheKey) {
                //广告点击
            }

            @Override
            public void onAdImpression(String cacheKey) {
                //广告展示
            }
        });
    AdManager.getInstance().loadAd(context, adRequest);
```
其中sceneName为每个广告场景的名字，每一个场景都不同。suffix是广告key的后缀，用于区别单个广告。

广告展示由AdDisplay和AllinoneAdView完成。
AdDisplay将各种广告源的素材分解组装成本地通用的广告素材类，同时将部分策略传递给AllinoneAdView。
AllinoneAdView获取到策略，交由内部的BaseNativeAdView组装成广告界面。
具体使用如下
```
AllinoneAdView allinoneAdView = AllinoneAdView.newAllinoneAdView(layoutId, null);
Intent intent = AdDisplay.makeIntent(adCacheKey, ad);
intent.putExtra(AdDisplay.KEY_XXX, value);
allinoneAdView.setData(intent);
View adView = allinoneAdView.getViewAndRemoveParent();
```
全屏广告的展示也是类似的，通过AdDisplay展示，代码如下
```
new AdDisplay.Builder(context, XXXActivity.class)
     .setFakeAdOwner(false)
     .setKey(adCacheKey)
     .setLayoutId(layoutId)
     .show(ad);
```
AdDisplay的相关参数如下：  
| key | 说明 | 变量类型 |
| ------- | :-----------------: | ---------: |
| KEY_KEY | 广告Cache key | String |
|KEY_STYLE|广告样式|int|
|KEY_LAYOUT_ID|广告layout的id|int| 
|KEY_FAKE_AD_OWNER|是否需要设置TaskDescription|boolean| 
,可自由定义，0则随机样式，如果设置KEY_LAYOUT_ID，则以KEY_LAYOUT_ID为主
，默认为true，true，则会修改activity的标题和icon
    /**
     * boolean值，是否需要设置TaskDescription，默认为true
     * true，则会修改activity的标题和icon
     */
    public static final String KEY_FAKE_AD_OWNER = "fale_ad_owner";
    /**
     * @see AdTouchType
     */
    public static final String KEY_TOUCH_TYPE = "touch_type";
    /**
     * int值，广告取消按钮大小（百分比）0~99，如设置50后，会把下载按钮分开成2个按钮，一个取消，一个下载
     * 默认0，0则不显示取消按钮
     */
    public static final String KEY_CANCEL_CLICK_AREA = "click_area";
    /**
     * @see AdStyleType int值，1：默认全屏广告，2：上部日历，下部广告，可上下滚动
     */
    public static final String KEY_STYLE_TYPE = "style_type";
    /**
     * boolean值：是否需要设置广告大图或视频的最大高度，默认不需要
     */
    public static final String KEY_LIMIT_AD_HEIGHT = "limit_ad_height";
    /**
     * int值，封面大图的最大高度，设置{@link AdDisplay#KEY_LIMIT_AD_HEIGHT}后有效
     */
    public static final String KEY_AD_COVER_MAX_HEIHGT = "ad_cover_max_height";
    /**
     * boolean值：是否需要检查fb广告的title和detail的文字能不能显示完整
     */
    public static final String KEY_CHECK_TITLE_AND_DETAIL_VIEW = "check_title_and_detail_view";
    /**
     * 场景名
     */
    public static final String KEY_SCENE_NAME = "scene_name";
    /**
     * 稀释值,目前只稀释fb
     */
    public static final String KEY_EXTRAS_TIME = "extras_time";
    /**
     * 广告图片默认id
     */
    public static final String KEY_DEFAULT_RES_ID = "default_res_id";
    /**
     * boolean值，自适应广告大图，默认false
     * true，则会根据图片比例对控件进行放大
     * false，图片本身按比例居中缩放
     */
    public static final String KEY_CHECK_ADAPTIVE_COVER_IMAGE = "check_cover_image";
Native广告接入，InAppStrage使用，BaseNatvieView使用
Native广告
全屏广告接入，AdDisplay使用
## 三、新广告源接入  
广告源分离
基础广告类介绍
## 四、其他  
Glide版本
编译文件

