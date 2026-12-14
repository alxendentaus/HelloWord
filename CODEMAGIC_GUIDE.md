# Codemagic 云端构建指南

代码已经推送到 GitHub:**https://github.com/alxendentaus/HelloWord**

> 注意:仓库名是 `HelloWord`(你创建时拼的),本地文件夹是 `hello_world`,不影响使用。

Codemagic 配置文件 `codemagic.yaml` 已经放在仓库根目录。下面是网页端的操作步骤。

---

## 第一步:注册并连接 Codemagic(约 2 分钟)

1. 打开 **https://codemagic.io/start/**
2. 用 **GitHub 账号登录**(Sign in with GitHub),授权 Codemagic 访问你的仓库。
3. 进入控制台后,点击 **Add application**:
   - 选择代码托管平台:**GitHub**
   - 找到并选择 `alxendentaus/HelloWord`
   - 选择构建配置方式:**codemagic.yaml**(重要!不要选 Workflow editor)
   - 点击 **Add application**

## 第二步:触发构建(约 1 分钟)

Codemagic 检测到仓库根目录的 `codemagic.yaml` 后,会自动创建一个叫 `ios-build` 的工作流。

触发方式二选一:
- **自动**:以后每次 `git push` 到 main 分支都会自动构建
- **手动**:在 Codemagic 项目页面点 **Start new build** → 选 `ios-build` → Start

首次构建大约 5-10 分钟(macOS 虚拟机启动 + Flutter 编译)。

## 第三步:查看产物

构建成功后:
- 在构建页面点 **Artifacts** 标签页
- 下载编译产物

**当前配置产出的是未签名的 `.app`**(因为还没有付费 Apple 账号),这是预期结果——它证明整个云端编译链路是通的。

---

## 关于签名:为什么现在是"未签名"

iOS App 要装到真机或上架,必须数字签名。Codemagic 云端签名**强制要求 Apple Developer Program 会员**(¥688/年),免费 Apple ID 无法在云端签名——这是苹果的政策,不是 Codemagic 的限制。

免费 Apple ID 的签名只能在 **Mac + Xcode** 上本地做(7 天有效),所以 Windows + 云端这条路,最终要装到手机,绕不开付费账号。

## 以后升级账号后如何启用正式签名(3 步)

等你有了 Apple Developer Program 账号:

1. **在 Codemagic 网页配置签名**
   - 项目 → Settings → Code signing identities
   - 上传你的 Distribution Certificate(.p12)和 Provisioning Profile
   - 或连接 App Store Connect API Key(自动签名)

2. **修改 Bundle ID**(避免用 example 前缀)
   - 把 `ios/Runner.xcodeproj/project.pbxproj` 里的 `com.example.helloWorld` 改成你自己的,例如 `com.yourname.helloworld`
   - 同步改 `codemagic.yaml` 里的 `BUNDLE_ID`
   - 同步改 `ios/ExportOptions.plist` 里的 `teamID`

3. **取消注释 codemagic.yaml 里的签名段落**
   - 取消注释 "Set up signing" 脚本段
   - 把 "Build iOS (unsigned)" 改成注释,启用 "Build signed IPA" 段
   - 推送后重新构建,即可产出可安装的 `.ipa`

---

## 常见问题

**Q: 构建失败,提示 Flutter 版本问题?**
A: `codemagic.yaml` 里写的是 `flutter: stable`,会自动用最新稳定版(与本地 3.50.3 一致)。

**Q: 免费额度用完怎么办?**
A: Codemagic 免费版每月 500 分钟 macOS 构建时间,个人学习足够。超了可按量付费。

**Q: 不想用 Codemagic,有替代吗?**
A:GitHub Actions 也提供 macOS runner,可以免费构建,配置类似。需要时可以让 AI 帮你写 `.github/workflows/ios-build.yml`。

**Q: 邮件通知收不到?**
A: 把 `codemagic.yaml` 里的 `your-email@example.com` 改成你的真实邮箱,重新推送。
