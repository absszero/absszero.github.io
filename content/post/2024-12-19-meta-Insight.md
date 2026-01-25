---
title: Meta Insight
date: 2024-12-19T13:14:41+08:00
draft: false
keywords: ["Meta", "Insight", "facebook", "instagram", "Business Suite" ]
---

最近有一個需求，之前我們每天會去查看張貼在 IG 以及 Facebook 粉絲專頁貼文的觸及率。需要每天觀察，主要是 Meta Business Suite 所提供的是一個累積數字，為了能夠記錄每天的變化。需要透過 API 的調用取得相關的數字。

距離上次接觸 Facebook API 已經是八年以前，很多地方都變得不太一樣了...


# 預先準備

- Facebook 帳號
- 粉絲專頁（粉專）
- IG 帳號

# 申請步驟

## 申請應用程式

- 使用案例選擇「其他」

    ![Screenshot 2024-12-18 at 09.12.52.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.12.52.png)

- 應用程式類型選擇 `Business`

    ![Screenshot 2024-12-18 at 09.13.10.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.13.10.png)


- 新增產品 `Instagram`, `行銷 API`

![Screenshot 2024-12-18 at 09.15.28.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.15.28.png)

## 申請 Meta Business Suite

把粉專、IG 、應用程式等等資源統一管理的整合平台。還可以設定排程貼文，授權不同使用者不同操作權限。也包括你跟粉絲互動的訊息、每一則貼文的洞察報告等等。

由於 API 權限要求的緣故，所以需要有 Meta Business Suite 的權限才能夠使用相關的 API。

![Screenshot 2024-12-18 at 09.22.41.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.22.41.png)

![Screenshot 2024-12-18 at 09.23.28.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.23.28.png)

## 把粉專跟ＩＧ 帳號加入 Meta Business Suite

![Screenshot 2024-12-18 at 09.18.49.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.18.49.png)

## 將粉絲專頁跟 IG 帳號做連結

[Connect or disconnect an Instagram account and your Page | Meta Business Help Center](https://www.facebook.com/business/help/connect-instagram-to-page)

![Screenshot 2024-12-18 at 09.27.03.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.27.03.png)

# API 步驟

## 取得 `用戶權杖`

透過 [圖形 API 測試工具](https://developers.facebook.com/tools/explorer)，取得所需權限：

- read_insights
- pages_show_list
- business_management
- instagram_basic
- instagram_manage_insights
- pages_read_engagement

    ![Screenshot 2024-12-18 at 09.33.13.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.33.13.png)


## 用戶憑證換長期用戶憑證

https://developers.facebook.com/docs/facebook-login/guides/access-tokens/get-long-lived/?locale=zh_HK

## 長期用戶憑證換長期粉絲專頁憑證

https://developers.facebook.com/docs/facebook-login/guides/access-tokens/get-long-lived/?locale=zh_HK

## 透過 **Post Insights API 取得洞察報告**

- https://developers.facebook.com/docs/graph-api/reference/post/insights?locale=zh_HK
- https://developers.facebook.com/docs/graph-api/reference/v21.0/insights

    ![Screenshot 2024-12-18 at 09.37.58.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.37.58.png)


## 透過 **IG Media Insights 取得洞察報告**

- https://developers.facebook.com/docs/instagram-platform/reference/instagram-media/insights

    ![Screenshot 2024-12-18 at 09.38.31.png](/2024-12-19-meta-Insight/Screenshot_2024-12-18_at_09.38.31.png)


# 踩坑

- 不要申請完新的 Facebook 帳號，立刻建立粉絲專頁、應用程式，會被 FB 認定是垃圾帳號遭到封鎖。（所以平常就要開始養帳號 😏 ）