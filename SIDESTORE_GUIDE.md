# SideStore 侧载指南 —— 免费 Apple ID + 手机自己续签

目标:把 Hello World 装到你的 iPhone,**不花一分钱**,每 7 天在手机上点一下(或自动)续签。

## 核心原理(先看懂)

iPhone 上任何 App 都必须签名才能运行。App Store 的 App 由苹果签名;我们自己的 App 要用**你自己的免费 Apple ID** 签名。免费签名有效期 7 天,到期"刷新"一下就再续 7 天,数据不丢。

SideStore 的作用:让 iPhone **自己给自己签名**,不用每次连电脑。

## 完整流程(三步)

```
第 1 步:电脑首次装 SideStore + 导出配对文件   ← 唯一一次需要电脑
第 2 步:Codemagic 产出未签名 IPA → 下载到手机
第 3 步:手机 SideStore 装 IPA → 开 VPN 自动续签
```

---

## 第 1 步:首次安装 SideStore(需要 Windows 电脑,只此一次)

### 准备
- Windows 电脑(你这台就行)
- iPhone + 数据线(能传数据的,不是只能充电的)
- 你的 Apple ID(需要开启**双重认证**)

### 操作

**1. 电脑装 Sideloadly(用来把 SideStore 装进手机)**
- 官网下载:https://sideloadly.io/ → 下载 Windows 版
- 如果提示缺驱动,先装 iTunes(官网版)

**2. 下载 SideStore IPA**
- 打开 https://github.com/SideStore/SideStore/releases
- 下载最新的 `SideStore.ipa`(文件名类似 SideStore.x.x.x.ipa)

**3. 用 Sideloadly 装 SideStore 到手机**
- 手机数据线连电脑,弹窗点"信任此电脑"
- 打开 Sideloadly,把刚下的 SideStore.ipa 拖进窗口
- 输入你的 Apple ID 邮箱和密码
  - 密码框如果提示需要"App 专用密码",去 https://appleid.apple.com 登录 → 安全 → 生成 App 专用密码
- 点 **Start**,等进度条走完
- 手机桌面出现 SideStore 图标 ✅

**4. 导出配对文件(pairing file)—— 关键一步**
- 数据线保持连接
- 从 https://github.com/GuideAir/iLoader 或其他配对工具下载 `iLoader`(Windows 版)
- 运行 iLoader,连接手机 → 导出 **pairing file**(.mobiledevicepairing 文件)
- 把这个文件传到手机(微信文件传输助手 / 邮件 / AirDrop 都行)

**5. 手机 SideStore 完成初始化**
- 首次打开 SideStore,会要求导入 pairing file → 选择刚传的文件导入
- 按提示在 设置 → 通用 → VPN与设备管理 里信任开发者证书
- 安装 **LocalDevVPN**(SideStore 用的 VPN,App Store 里搜不到,通过 SideStore 或描述文件安装)
  - 新版本可能叫 StosVPN / SideVPN,按 SideStore 提示安装对应的即可

> 到这里,手机已经具备"自己签名+自己续签"的能力。以后不用再连电脑。

---

## 第 2 步:拿到 Hello World 的未签名 IPA

**方式 A(推荐):Codemagic 云端自动构建**
1. 打开 https://codemagic.io/start → GitHub 登录 → Add application → 选 `alxendentaus/HelloWord` → 配置方式选 **codemagic.yaml**
2. 触发构建(推送代码或手动 Start new build)
3. 我已把配置改成产出**未签名 IPA**:`HelloWorld-unsigned.ipa`
4. 构建完成后在 Artifacts 页下载这个 IPA,传到 iPhone(文件 App / 微信 / 邮件都行)

**方式 B:以后你有了 Mac,本地一条命令**
```
flutter build ipa --no-codesign
```
产物在 `build/ios/output/ios/`。

---

## 第 3 步:手机 SideStore 安装 + 续签(日常操作)

### 安装 IPA
1. 在 iPhone 的"文件"App 里找到 `HelloWorld-unsigned.ipa`
2. 打开 SideStore → 底部 **My Apps** → 左上角 **+**
3. 选择"从文件安装" → 选中那个 IPA
4. 等待签名 + 安装完成,桌面出现 Hello World 图标 ✅

### 7 天续签(这是你要的"自己点")
- 打开 SideStore → **My Apps** → 点 **Refresh All**(或单个 App 旁的刷新按钮)
- 前提:**连着 WiFi + VPN 开着**
- 刷新一次 = 再续 7 天,数据不丢
- 高级:装了 LocalDevVPN 后,SideStore 可设置后台自动刷新,连手动点都省了

### 重要提醒
- SideStore 占用一个 **VPN 槽位**,和其他 VPN 不能同时开
- 免费 Apple ID **最多同时装 3 个**侧载 App,超了要先删旧的
- 续签必须连 WiFi(或 VPN),纯蜂窝数据有时不行
- iOS 大版本更新后配对文件可能失效,需要重做第 1 步

---

## 常见问题

**Q: SideStore 装不上,提示证书问题?**
A: 确认 Apple ID 开了双重认证;App 专用密码要去 appleid.apple.com 生成,不是登录密码。

**Q: IPA 安装卡住 / 失败?**
A: 确保 WiFi 稳定、VPN 开着、SideStore 别从后台划掉。失败就重启 SideStore 重试。

**Q: 一定要电脑吗?**
A: 只有**首次装 SideStore + 导出配对文件**需要电脑一次。之后装 App、续签全在手机上。

**Q: 7 天忘了续签,App 打不开了?**
A: 打开 SideStore 刷新一下就好,数据不会丢。

**Q: 证书被苹果吊销怎么办?**
A: 免费个人签名一般不会被吊销(不像企业证书)。真遇到了就用同一 Apple ID 重新签名安装。
