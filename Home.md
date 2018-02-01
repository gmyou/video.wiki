## VAST v3.0

### 1. General Overview

1.1. [How VAST Works](https://github.com/gmyou/video/wiki/How-VAST-Works) 

1.2. [Ad Types Supported by VAST](https://github.com/gmyou/video/wiki/Ad-Types-Supported-by-VAST)

1.2.1. [Linear Ads](https://github.com/gmyou/video/wiki/Ad-Types-Supported-by-VAST#linear-ads)

1.2.2. [Companion Ads](https://github.com/gmyou/video/wiki/Ad-Types-Supported-by-VAST#companion-ads)

1.2.3. [Nonlinear Ads](https://github.com/gmyou/video/wiki/Ad-Types-Supported-by-VAST#nonlinear-ads)

1.2.4. [Ad Pods](https://github.com/gmyou/video/wiki/Ad-Types-Supported-by-VAST#nonlinear-ads)

1.3. [What VAST is Not](https://github.com/gmyou/video/wiki/What-VAST-is-Not)

### 2. VAST Implementation Details

2.1. [Compliance](https://github.com/gmyou/video/wiki/Compliance#compliance)

2.2. [General VAST Document Structure](https://github.com/gmyou/video/wiki/General-VAST-Document-Structure)

2.2.1 [Declaring the VAST response](https://github.com/gmyou/video/wiki/General-VAST-Document-Structure#declaring-the-vast-response)

2.2.2 [The Root `<Ad>` Element](https://github.com/gmyou/video/wiki/General-VAST-Document-Structure#the-root-ad-element)

2.2.3 [The Wrapper Element](https://github.com/gmyou/video/wiki/The--Wrapper-&-InLine--Element#the-wrapper-element)

2.2.4 [The InLine Element](https://github.com/gmyou/video/wiki/The--Wrapper-&-InLine--Element#the-inline-element)

2.2.5 [VAST Tracking](https://github.com/gmyou/video/wiki/VAST-Tracking)

2.2.5.1 [Summary of VAST Tracking Elements](https://github.com/gmyou/video/wiki/VAST-Tracking#summary-of-vast-tracking-elements)

2.2.5.2 [ClickThrough and ClickTracking Elements](https://github.com/gmyou/video/wiki/ClickThrough-and-ClickTracking-Elements)

2.2.5.3 [The `<Impression>` Element](https://github.com/gmyou/video/wiki/The-Impression-Element#the-impression-element)

2-2-5-4 [Impression vs. `Start` Event](https://github.com/gmyou/video/wiki/The-Impression-Element#impression-vs-start-event)

2-2-5-5 [Multiple Impressions](https://github.com/gmyou/video/wiki/The-Impression-Element#multiple-impressions)

2-2-5-6 [Tracking Records for Multiple Parties](https://github.com/gmyou/video/wiki/The-Impression-Element#tracking-records-for-multiple-parties)

2-2-6 [The `<Creatives>` Element](https://github.com/gmyou/video/wiki/The-Creatives-Element#the-creatives-element)

2-3 [VAST Requirements by Compliance Format](https://github.com/gmyou/video/wiki/VAST-Requirements-by-Compliance-Format)

2.3.1~2.3.1.5 [Linear Ad Format](https://github.com/gmyou/video/wiki/Linear-Ad-Format)

2.3.1.6 [The Optional `<VideoClicks>` Element](https://github.com/gmyou/video/wiki/The-Optional-Element#the-optional--element)

2.3.1.7 [Tracking Linear Creative](https://github.com/gmyou/video/wiki/The-Optional-Element#tracking-linear-creative)

2.3.1.8 [Multiple Tracking Events of the Same Type](https://github.com/gmyou/video/wiki/Multiple-Tracking-Events-of-the-Same-Type#multiple-tracking-events-of-the-same-type)

2.3.1.9 [Executable Media Files](https://github.com/gmyou/video/wiki/Multiple-Tracking-Events-of-the-Same-Type#executable-media-files)

2.3.1.10 [The Optional <AdParameters> Element](https://github.com/gmyou/video/wiki/Multiple-Tracking-Events-of-the-Same-Type#the-optional-adparameters-element)

2.3.2 [Skippable Linear Creative](https://github.com/gmyou/video/wiki/Skippable-Linear-Creative)

2.3.3 [Companion Ad Format](https://github.com/gmyou/video/wiki/Companion-Ad-Format#companion-ad-format)
* 2.3.3.* [Other Companion Elements](https://github.com/gmyou/video/wiki/Other-Companion-Elements)

2.3.4 [NonLinear Ad Format](https://github.com/gmyou/video/wiki/NonLinear-Ad-Format)
* 2.3.4.1 [Tracking NonLinear Creative](https://github.com/gmyou/video/wiki/Tracking-NonLinear-Creative#tracking-nonlinear-creative)
* 2.3.4.2 [Tracking NonLinear Creative](https://github.com/gmyou/video/wiki/Tracking-NonLinear-Creative#tracking-nonlinear-creative)

2.3.5 [Ad Pods](https://github.com/gmyou/video/wiki/Ad-Pods#ad-pods)

2.4 [General VAST Requirements](https://github.com/gmyou/video/wiki/General-VAST-Requirements#general-vast-requirements)

2.4.1.* [Wrapper Chain and Multiple Ad Management Using Attributes](https://github.com/gmyou/video/wiki/Wrapper-Chain-and-Multiple-Ad-Management-Using-Attributes#wrapper-chain-and-multiple-ad-management-using-attributes)

2.4.2 [Error Reporting](https://github.com/gmyou/video/wiki/Error-Reporting#error-reporting)

2.4.3 [Industry Icon Support](https://github.com/gmyou/video/wiki/Industry-Icon-Support#industry-icon-support)

2.4.3.3 [Attributes for the `<Icon>` Element](https://github.com/gmyou/video/wiki/Attributes-for-the-Icon-Element#attributes-for-the-icon-element)

2.4.3.5 [Icon Clicks and Tracking](https://github.com/gmyou/video/wiki/Icon-Clicks-and-Tracking#icon-clicks-and-tracking)

2.4.4. [Macros](https://github.com/gmyou/video/wiki/Macros#macros)

### 3. [Supporting Other Initiatives in VAST](https://github.com/gmyou/video/wiki/Supporting-Other-Initiatives-in-VAST#supporting-other-initiatives-in-vast)

### 4. [Testing Protocols](https://github.com/gmyou/video/wiki/Testing-Protocols#testing-protocols)

### 5. [Migration from VAST 2.0 to 3.0](https://github.com/gmyou/video/wiki/Migration-from-VAST-2.0-to-3.0#migration-from-vast-20-to-30)

### 6. Human Readable VAST XML Schema
![](https://github.com/gmyou/video/blob/master/asset/wiki/6-1.png?raw=true)
![](https://github.com/gmyou/video/blob/master/asset/wiki/6-2.png?raw=true)
![](https://github.com/gmyou/video/blob/master/asset/wiki/6-3.png?raw=true)
* 나열된 요소 중 하나가 필요하거나 요소의 요구 사항이 상위 요소가 사용되는지 여부에 따라 다릅니다. 인라인 소재의 경우 Linear, NonLinearAds 또는 CompanionAd의 요소 중 적어도 하나 이상이 필요합니다.

### 7. [VAST Terminology](https://github.com/gmyou/video/wiki/VAST-Terminology#vast-terminology)