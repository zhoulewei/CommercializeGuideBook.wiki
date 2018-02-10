一、 基本接入

基础配置

商业化的代码网址为CommercializeSDK.git，其中包括基础广告，SVIP，应用通用的lib包等。其中广告核心代码包为commercialize_base。

商业化广告配置文件为CommercializeSDK和CommercializeConfig。

CommercializeSDK是一个单例的初始化类，广告的初始化基本由此类实现。

CommercializeConfig是一个保存默认参数的类，广告的基础信息通过此类由各个应用写入。

常见参数有：

- batmobiKey bat的key,每个应用独有
- appsflyerKey appsfly的key,共有
- isOpenAdShieldTime 是否开启广告屏蔽时间，默认不开启，开启后，应用外广告1~6点不展示广告
- entranceId 1.主包 2.主题 999.测试。主包、扒皮包或者测试包这个分别对应上面的1、2、999。
- isNeedAd 是否开启应用外广告
- funIdXXX 场景的策略id。通过策略id获取广告配置,包括广告开关，延时，间隔，次数等等。
- XXXPlacementId 场景的广告id。通过广告id获取对应广告，包括相关广告类型，优先级等。

应用通过在Application中配置商业化信息来使用应用外广告，具体使用如下：

    CommercializeConfig config = new CommercializeConfig.Builder()
        .setBatmobiKey(BatmobiConstant.BATMOBI_APPKEY)
        .setAppsflyerKey(BatmobiConstant.APPSFLYER_DEV_KEY)
        .setAppLovinSdkKey(BatmobiConstant.APPLOVIN_APPKEY)
        .setOpenAdShieldTime(true)
        .setGiftboxPlacementId(BatmobiConstant.BatmobiAdPlacementID.PLACEMENTID_NATIVE_GIFT_BOX)
        .setAppExitPlacementId(BatmobiConstant.BatmobiAdPlacementID.PLACEMENTID_NATIVE_FULL_SCREEN)
        .setWifiPlacementId(BatmobiConstant.BatmobiAdPlacementID.PLACEMENTID_NATIVE_WIFI)
        .setUnlockPlacementId(BatmobiConstant.BatmobiAdPlacementID.PLACEMENTID_NATIVE_UNLOCK)
        .setNotificationPlacementId(BatmobiConstant.BatmobiAdPlacementID.PLACEMENTID_NATIVE_NOTIFICATION)
        .setFloatingPlacementId(BatmobiConstant.BatmobiAdPlacementID.PLACEMENTID_NATIVE_FLOATING)
        .setFunIdGiftbox(CameraStrategyConstant.FUN_ID_AD_GIFTBOX)
        .setFunIdAppExit(CameraStrategyConstant.FUN_ID_AD_APP_SWITCH)
        .setFunIdWifi(CameraStrategyConstant.FUN_ID_AD_WIFI_CONNECTION)
        .setFunIdUnlock(CameraStrategyConstant.FUN_ID_AD_UNLOCK)
        .setFunIdNotification(CameraStrategyConstant.FUN_ID_AD_NotificationFunId)
        .setFunIdFloating(CameraStrategyConstant.FUN_ID_AD_FLOATING)
        .build();
    CommercializeSDK.setup(context, config, context);

配置完之后，应用外广告基本可以使用了。

 注：wifi广告需要额外调用WifiScan.getInstance().init(application);才可正常运行。

需要注意的是，初始化广告都会伴随着

    AdEvadeChecker.getInstance().init(getString(R.string.app_name),
             ((BitmapDrawable) getResources().getDrawable(R.mipmap.ic_launcher)).getBitmap(),
             "Advertisement",
             ((BitmapDrawable) getResources().getDrawable(R.drawable.commercialize_ad_icon)).getBitmap());
    registerActivityLifecycleCallbacks(AdEvadeChecker.getInstance());

这是隐藏应用外广告activity的来源应用，防止广告审查及影响留存。

二、应用内接入

应用内广告分为两种，全屏广告跟native广告。广告的请求跟销毁由AdProvider 负责，策略由InappStrategyBean记录。InappAdManager 根据策略判断广告是否可请求或展示。

策略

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

判断是否请求的方法：

        //获取策略配置
        InappStrategyBean.InappStrategyConfig config = InappAdManager.getInstance().getStrategyConfig(funId);
        //判断是否满足请求条件
        if (!InappAdManager.getInstance().needRequest(funId, unitId, sceneName, suffix, config)) {
            return;
        }
        //根绝策略获取广告位id
        unitId = config.getAdUnitId(index, unitId);
    
        AdProvider(@NonNull String sceneName, @NonNull String unitId, int funId)

判断是否展示的方法：

    //判断触发条件是否满足
    InappStrategyBean.InappStrategyConfig strategyConfig = InappAdManager.getInstance().getStrategyConfig(funId);
    if(strategyConfig != null && adTriggerType != -1 && !strategyConfig.meetAdTrigger(adTriggerType)) {
        return;
    }

基础广告逻辑

所有广告都经由AdManager调控。AdMangager负责广告的请求，缓存，销毁。里面维护了HashMap作为广告的缓存，为每个场景广告创建一个AdCacheKey对应存入缓存。主要的接口如下：

- hasAd(Stirng adkey):boolean   是否有广告
- hasAdAndInvalid(String adkey):boolean   广告是否过期
- loadAd(Context, AdRequest):String  加载广告，返回广告的key
- destoryAd(String):void  销毁广告，未展示过的广告不销毁
- destroyAd(String, boolean):void  是否强制销毁广告
- destoryAll():void  销毁所有广告
- createRequest():AdRequest  创建广告请求类。
- getAd(String):Object  返回广告对象
- isShowing(String):boolean  广告是否正在展示
- getAdType(String):int  获取广告类型。
- equals(Object, Object):boolean  两广告内容是否相同
- isAdMainActivity(Activity):boolean  当前activity是否是广告
- destroyActivity(Activity):boolean  销毁广告Activity，传入activity是广告且销毁成功时返回true 

广告加载

应用内广告的加载由AdProvider完成，通过AdProvider.load()加载广告，内部的具体操作为：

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

注：其中sceneName为每个广告场景的名字，每一个场景都不同。suffix是广告key的后缀，用于区别单个广告。

广告展示

广告的展示由于各个位置不同，由各个场景独立实现，基本分为两部分，Native广告跟全屏广告。

两种广告的展示都由AdDisplay负责分发，AdDisplay的相关参数如下：  

- KEY_KEY:String    广告Cache key 
- KEY_STYLE:int    广告样式,可自由定义，0则随机样式，如果设置KEY_LAYOUT_ID，则以KEY_LAYOUT_ID为主
- KEY_LAYOUT_ID:int    广告layout的id
- KEY_FAKE_AD_OWNER:boolean    是否需要设置TaskDescription，默认为true，true，则会修改activity的标题和icon
- KEY_TOUCH_TYPE:AdTouchType     广告点击触发时机，策略下发
- KEY_CANCEL_CLICK_AREA:int    广告取消按钮大小（百分比）0~99，如设置50后，会把下载按钮分开成2个按钮，一个取消，一个下载,默认0，0则不显示取消按钮，策略下发
- KEY_STYLE_TYPE:int    全屏广告样式，1：默认全屏广告，2：上部日历，下部广告，可上下滚动，策略下发
- KEY_LIMIT_AD_HEIGHT:boolean    是否需要设置广告大图或视频的最大高度，默认不需要
- KEY_AD_COVER_MAX_HEIHGT:int    封面大图的最大高度，设置KEY_LIMIT_AD_HEIGHT后有效
- KEY_CHECK_TITLE_AND_DETAIL_VIEW:boolean     是否需要检查fb广告的title和detail的文字能不能显示完整
- KEY_SCENE_NAME:String    场景名，唯一
- KEY_EXTRAS_TIME:int    稀释值,稀释点击率，点击率过高会引起排查
- KEY_DEFAULT_RES_ID:int    广告图片默认id
- KEY_CHECK_ADAPTIVE_COVER_IMAGE:boolean    自适应广告大图，默认false。true，则会根据图片比例对控件进行放大;false，图片本身按比例居中缩放    

其中，Native广告通过AdDisplay将各种广告源的素材分解组装成本地通用的广告素材类，由AllinoneAdView处理。

具体使用如下

    AllinoneAdView allinoneAdView = AllinoneAdView.newAllinoneAdView(layoutId, null);
    Intent intent = AdDisplay.makeIntent(adCacheKey, ad);
    intent.putExtra(AdDisplay.KEY_XXX, value);
    allinoneAdView.setData(intent);
    View adView = allinoneAdView.getViewAndRemoveParent();

AllinoneAdView获取到策略，交由内部的BaseNativeAdView组装成广告界面。

BaseNativeAdView是广告View的基本展示单位。广告的不同展示样式也是通过实现此类的layout样式实现。

全屏广告包括下发的全屏广告和Native组装的全屏，展示也是通过AdDisplay展示，代码如下

    new AdDisplay.Builder(context, XXXActivity.class)
         .setFakeAdOwner(false)
         .setKey(adCacheKey)
         .setLayoutId(layoutId)
         .show(ad);

广告销毁

广告在展示过后需要销毁，应用内广告调用相应的AdProvider.destroy()销毁。若有AllinoneAdView，应调用AllinoneAdView.destroy销毁相关界面。内部实现逻辑如下：

    AdManager.getInstance().destoryAd(key);

三、新广告源接入

目前所有广告都继承于AbstractThirdParty，这是广告的基础类。其中重点的变量跟函数如下：

- com.allinone.ads.Ad    原始的广告
- adObject     下发的广告，多数为继承于AbstractThirdParty的类
- AdListener    给本地的回调
- ThirdPartySDKListener    给bat的回调
- PlacementId    广告位id
- SceneName    场景名字，广告用于那个场景
- CacheKey    广告key,存放于AdManager中的标志
- State    广告状态，包括加载中，加载成功，显示中，点击，关闭等
- setAdListener(Ad, AdListener, ThirdPartySDkListener):void    初始化设置
- isVaild():boolean    是否有效
- destory():void    销毁广告
- destoryInternal():void    虚函数，子类处理关于销毁的动作
- load(String unitId):void    请求广告
- loadInternal()    虚函数，每个广告源各自处理自己加载动作。
- onAdRequest()    广告开始请求回调
- onAdLoaded(Object)   广告填充回调
- onAdError(String)    广告请求失败回调
- onAdClicked()    广告点击回调
- onAdImpression()    广告展示回调
- onAdClose()   广告关闭回调
- registerViewForInteraction(View,View,List<View>):void    注册广告可点击的View，参数分别为广告View,按钮View,其他可点击View。部分广告以此作为展示标志
- unregisterViewForInteraction():void    注销广告点击。
- getAdType()    获取广告的类型
- sdkName()    广告类型字段，用于广告优先级判断

新广告接入时，主要实现的是loadInternal函数，需要处理新广告源的加载，以及各个状态调用相应父类的回调。

不同的广告类型出了继承基础类之外，还需根据不同广告类型继承相应的接口。目前有三种广告类型，对应接口为：

1. native广告，对应INativeAd。主要实现获取广告素材的接口。
2. banner广告，对应IViewAd。主要实现获取对应banner view的接口。
3. 全屏广告，对应IInterstitialAd。主要实现广告自身展示的接口。

在加入广告源时，将新的广告放于commercialize_base/ad-source中，以src,src-no-op分别实现正常加载跟空加载的情况，方便应用选择广告源。

已Mopub广告为例，在src中，应实现正常的广告加载流程，代码如下：

    	@Override
        protected void loadInternal() {
            final MopubNativeAd.MopubNativeHolder mopubNativeHolder = new MopubNativeAd.MopubNativeHolder();
            final MoPubNative moPubNative = new MoPubNative(mContext, mPlacementId, new MoPubNative.MoPubNativeNetworkListener() {
                public void onNativeLoad(com.mopub.nativeads.NativeAd nativeAd) {
                    DLog.v(TAG, "onNativeLoad");
                    BaseNativeAd baseNativeAd = nativeAd.getBaseNativeAd();
                    if (baseNativeAd instanceof StaticNativeAd) {
                        nativeAd.setMoPubNativeEventListener(new com.mopub.nativeads.NativeAd.MoPubNativeEventListener() {
                            public void onImpression(View view) {
                                DLog.v(TAG, "onImpression");
                                MopubNativeAd.this.onAdImpression();
                            }
    
                            public void onClick(View view) {
                                DLog.v(TAG, "onClick");
                                MopubNativeAd.this.onAdClicked();
                            }
                        });
                        if (MopubNativeAd.this.mThirdPartySDKListener != null) {
                            mopubNativeHolder.setNativeAd(nativeAd);
                            mopubNativeHolder.setStaticNativeAd((StaticNativeAd) baseNativeAd);
                            MopubNativeAd.this.onAdLoaded(mopubNativeHolder);
                        }
                    } else {
                        mopubNativeHolder.destory();
                        MopubNativeAd.this.onAdError("load success, but not StaticNativeAd");
                    }
    
                }
    
                public void onNativeFail(NativeErrorCode nativeErrorCode) {
                    DLog.e(TAG, "onNativeFail:" + nativeErrorCode.toString());
                    mopubNativeHolder.destory();
                    MopubNativeAd.this.onAdError(nativeErrorCode.toString());
                }
            });
            if (MopubNativeAd.this.mMoPubAdRenderer != null) {
                moPubNative.registerAdRenderer(MopubNativeAd.this.mMoPubAdRenderer);
            } else {
                moPubNative.registerAdRenderer(new MoPubAdRenderer<StaticNativeAd>() {
                    @NonNull
                    public View createAdView(@NonNull Context context, @Nullable ViewGroup viewGroup) {
                        return null;
                    }
    
                    public void renderAdView(@NonNull View view, @NonNull StaticNativeAd baseNativeAd) {
                    }
    
                    public boolean supports(@NonNull BaseNativeAd baseNativeAd) {
                        return baseNativeAd instanceof StaticNativeAd;
                    }
                });
            }
            mopubNativeHolder.setMoPubNative(moPubNative);
    
            moPubNative.makeRequest();
        }
    
        @Override
        public String sdkName() {
            return "mop_ban";
        }
    
        @Override
        protected void destroyInternal(Object object) {
            if (object != null && object instanceof MopubNativeHolder) {
                MopubNativeHolder holder = (MopubNativeHolder) object;
                holder.destory();
            }
        }

上述代码将Mopub广告自带的广告流程通过现有的广告接口重实现了一次，基本实现了广告完整的流程，包括广告的加载，以及相关加载成功，失败，点击等的回调。

而在src-no-op中，则直接返回错误即可，代码如下：

    	@Override
        protected void loadInternal() {
            onAdError("mopub not support...");
        }
    
        @Override
        public String sdkName() {
            return "mop_ban";
        }
    
        @Override
        protected void destroyInternal(Object object) {
        }

这里需要注意的是，loadInternal需要调用onAdError，表示当前广告流程结束，才会继续加载下一个优先级的广告。sdkName()同样需要返回相同的内容。

四、其他

广告政策

广告政策是广告组规定的接入广告规则，违反政策可能会导致广告组不下发广告，情节严重甚至会被封号。下面列出主要的广告政策网址：

1. facebook广告政策网址：https://developers.facebook.com/docs/audience-network/policy
2. facebook广告设计指南：https://developers.facebook.com/docs/audience-network/guidelines/native-ads
3. 11月1日前更新内容：https://www.facebook.com/audiencenetwork/news-and-insights/required-changes-for-audience-network-publishers
4. facebook blueprint 学习课堂：https://facebook.exceedlms.com/student/home
5. admob广告政策：https://support.google.com/admob/answer/6128543?hl=zh-Hans&ref_topic=2745287 

Glide版本

应用Image加载使用Glide，现行应用使用的版本有3.7.0，4.3.1两个版本，存放于commercialize_base/third_party/glide中， 通过build文件中的变量glideVersion才选择使用哪个版本，默认使用4.3.1版本。
