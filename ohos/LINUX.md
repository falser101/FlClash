# 在 Linux 上编译并装到手机

这是 2026-12-31 在一台 Arch/CachyOS 上把 FlClash 编成 HarmonyOS HAP 并签名时实际踩过的坑。家里如果也是 Linux，按这个顺序做，不要用普通 Flutter。

仓库里的短说明在 [`.agents/commands.md`](../.agents/commands.md) 的 HarmonyOS 一节。发布用的未签名包是 `dart tool/package.dart ohos`。要装到自己手机上，用下面的 `dart tool/ohos.dart install`。

先拉包含拖动手势补丁的代码（`25f33c8a` 及之后）。没有这个补丁，鸿蒙版 Flutter 会在 `TargetPlatform.ohos` 上报编译错误。

## 这次用过的版本

| 东西 | 版本 |
| --- | --- |
| 命令行工具 / SDK | command-line-tools 26.0.1.450，API 26。CI 的 `build.yaml` 也钉这一版 |
| Flutter 鸿蒙移植 | 标签 `3.50.0+ohos-0.0.1-pre`，提交 `9b4e3db89ed77afbfe625e074e78b70e4c6d928e` |
| Rust | `1.100.0`，再加目标 `aarch64-unknown-linux-ohos` |
| Java | 17。hvigor 和签名工具都从 `PATH` 里找 `java` |
| 手机 | 这次是 Mate 70 Pro+，OpenHarmony 7.0.0.130（API 26），无线调试 |

普通 Flutter 3.50 编不出这个 HAP。`dart` 也要用鸿蒙移植自带的那个，系统里没有 `dart` 是正常的。

磁盘要留够。Flutter 引擎、一份完整构建树，再加上 Concord 的 release 链接，几十 GB 很常见。链接 `concord_ohos` 时一个 `rustc` 进程到过大约 7 GB 内存。内存小的话这一步会换页，看起来像卡住。

## 1. 命令行工具

假设工具解压在 `$OHOS_TOOLS`（这台机器是 `/data/harmonyos/command-line-tools`）。每次新开终端先放好环境。SDK 自带的 Node 不要放到系统 Node 前面，`ohpm` 和 `hvigorw` 会自己用 `NODE_HOME`。

```bash
export COMMANDLINE_TOOL_DIR="$OHOS_TOOLS"
export HOS_SDK_HOME="$COMMANDLINE_TOOL_DIR/sdk"
export OHOS_NDK_HOME="$HOS_SDK_HOME/default/openharmony"
export HDC_HOME="$OHOS_NDK_HOME/toolchains"
export NODE_HOME="$COMMANDLINE_TOOL_DIR/tool/node"
export PATH="$COMMANDLINE_TOOL_DIR/bin:$HDC_HOME:$PATH"
```

`flutter doctor` 里 HarmonyOS toolchain 应为勾。它要能找到 `ohpm`、`hvigorw`、`hdc` 和这份 SDK。Android SDK 和 Chrome 没有不影响这个包。

## 2. 鸿蒙版 Flutter

不要把 `FLUTTER_OHOS` 指到普通 Flutter。按 CI 的钉扎克隆，浅克隆即可：

```bash
git init -q "$FLUTTER_OHOS_ROOT"
git -C "$FLUTTER_OHOS_ROOT" remote add origin https://gitcode.com/CPF-Flutter/flutter_flutter.git
git -C "$FLUTTER_OHOS_ROOT" fetch --depth 10 origin \
  9b4e3db89ed77afbfe625e074e78b70e4c6d928e \
  refs/tags/3.50.0+ohos-0.0.1-pre:refs/tags/3.50.0+ohos-0.0.1-pre
git -C "$FLUTTER_OHOS_ROOT" checkout -q 9b4e3db89ed77afbfe625e074e78b70e4c6d928e
"$FLUTTER_OHOS_ROOT/bin/flutter" --version
```

第一次运行会从华为云拉 Linux 的 Dart SDK，并编译 flutter 工具，成功时版本行是 `Flutter 3.50.0+ohos-0.0.1-pre`。

```bash
export PATH="$FLUTTER_OHOS_ROOT/bin:$PATH"
export FLUTTER_OHOS="$FLUTTER_OHOS_ROOT/bin/flutter"
```

## 3. Rust 目标

`concord`、`plugins/bridge/rust`、`services/tunnel` 都钉 `1.100.0`。只给当前默认工具链（这台机器当时是 1.98）加目标是不够的，编译会用 1.100。`concord/rust-toolchain.toml` 的 `targets` 里没有鸿蒙，所以 `rustup toolchain install` 不会自动带上它。

在这三个目录里各执行一次：

```bash
rustup toolchain install
rustup target add aarch64-unknown-linux-ohos
```

或者只做一遍：

```bash
rustup toolchain install 1.100.0
rustup target add aarch64-unknown-linux-ohos --toolchain 1.100.0
```

## 4. 子模块和依赖

`.gitmodules` 里是 SSH 地址。没有 GitHub SSH 密钥时用 HTTPS：

```bash
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init --recursive
```

漏了这一步，`flutter pub get` 会报 `prism_ui from path which doesn't exist`。`concord/` 是空目录时同样要先初始化。

鸿蒙依赖仓库里有 Git LFS 文件（`video_player` 示例里的 mp4）。没装 `git-lfs` 时 checkout 失败，错误是 `git-lfs: command not found` 和 `smudge filter lfs failed`。这个视频不参与 HAP。不要为了它去配 sudo，编译前加上：

```bash
export GIT_LFS_SKIP_SMUDGE=1
```

然后在仓库根目录用鸿蒙 Flutter 拉依赖。根目录没有 `pubspec_overrides.yaml`，这是对的，鸿蒙插件分叉只存在于 `build/ohos/tree` 那份拷贝里。

```bash
flutter pub get
```

没跑过这次 `pub get` 就执行 `dart tool/ohos.dart`，会报 `Couldn't resolve the package 'path'`。

## 5. 新建调试证书

不要用以前的 `kettu-debug.p12`、`app-chain.cer` 或 `debug-profile.p7b`。那些绑的是别的包名和另一台设备。应用密钥要新做一把。SDK 里的 `OpenHarmony.p12` 只用来给这把新钥匙签发证书、并给 Profile 签名，不要把它当成应用自己的 keystore。

手机先连上。Profile 里要写这台机器的 UDID，换手机就要重新签 Profile，密钥可以留着。

```bash
hdc tconn 192.168.x.x:端口
hdc shell bm get --udid
```

输出里取那一行十六进制，不要把 `udid of current device is :` 这句放进去。

下面这组命令在空目录里生成新钥匙、证书链和调试 Profile。包名用仓库里的 `com.follow.clash`。`APP_PASS` 自己定，口令文件只有这一行。SDK 样本库的口令是公开的 `123456`，只用于签发，不要写成应用口令。

`root.cer` 和 `sub.cer` 必须是 `keytool` 导出的 DER。把 PEM 传给 `generate-app-cert` 会报 `ERROR: 11012005 Not support file`。

```bash
export SIGN_DIR="$HOME/flclash-ohos-sign"
export BUNDLE=com.follow.clash
export APP_PASS='自己定的口令'
export SDK_PASS=123456
export UDID='上面 bm get --udid 的那一行'
mkdir -p "$SIGN_DIR"
chmod 700 "$SIGN_DIR"
printf '%s\n' "$APP_PASS" > "$SIGN_DIR/password"
chmod 600 "$SIGN_DIR/password"

LIB="$HOS_SDK_HOME/default/openharmony/toolchains/lib"
JAR="$LIB/hap-sign-tool.jar"
SDK_KS="$LIB/OpenHarmony.p12"

keytool -exportcert -keystore "$SDK_KS" -storetype PKCS12 -storepass "$SDK_PASS" \
  -alias "openharmony application root ca" -file "$SIGN_DIR/root.cer"
keytool -exportcert -keystore "$SDK_KS" -storetype PKCS12 -storepass "$SDK_PASS" \
  -alias "openharmony application ca" -file "$SIGN_DIR/sub.cer"

java -jar "$JAR" generate-keypair \
  -keyAlias flclash-debug -keyPwd "$APP_PASS" \
  -keyAlg ECC -keySize NIST-P-256 \
  -keystoreFile "$SIGN_DIR/flclash-debug.p12" -keystorePwd "$APP_PASS"

java -jar "$JAR" generate-app-cert \
  -keyAlias flclash-debug -keyPwd "$APP_PASS" \
  -issuer "C=CN,O=OpenHarmony,OU=OpenHarmony Team,CN=OpenHarmony Application CA" \
  -issuerKeyAlias "openharmony application ca" -issuerKeyPwd "$SDK_PASS" \
  -issuerKeystoreFile "$SDK_KS" -issuerKeystorePwd "$SDK_PASS" \
  -subject "C=CN,O=FlClash,OU=FlClash,CN=FlClash Debug" \
  -validity 365 -signAlg SHA256withECDSA \
  -keystoreFile "$SIGN_DIR/flclash-debug.p12" -keystorePwd "$APP_PASS" \
  -outForm cert -outFile "$SIGN_DIR/leaf.cer"

java -jar "$JAR" generate-app-cert \
  -keyAlias flclash-debug -keyPwd "$APP_PASS" \
  -issuer "C=CN,O=OpenHarmony,OU=OpenHarmony Team,CN=OpenHarmony Application CA" \
  -issuerKeyAlias "openharmony application ca" -issuerKeyPwd "$SDK_PASS" \
  -issuerKeystoreFile "$SDK_KS" -issuerKeystorePwd "$SDK_PASS" \
  -subject "C=CN,O=FlClash,OU=FlClash,CN=FlClash Debug" \
  -validity 365 -signAlg SHA256withECDSA \
  -keystoreFile "$SIGN_DIR/flclash-debug.p12" -keystorePwd "$APP_PASS" \
  -rootCaCertFile "$SIGN_DIR/root.cer" -subCaCertFile "$SIGN_DIR/sub.cer" \
  -outForm certChain -outFile "$SIGN_DIR/flclash-chain.cer"
```

Profile 里的 `development-certificate` 只要叶子证书。签 HAP 时用的是上面的证书链，链的顺序是叶子、Application CA、Root CA。只拿叶子去签 HAP 会报：

```text
ERROR: 11013004 Profile cert must a cert chain
```

```bash
python3 - << 'PY'
import json, os, time, uuid
from pathlib import Path
sign = Path(os.environ["SIGN_DIR"])
now = int(time.time())
leaf = (sign / "leaf.cer").read_text().strip()
profile = {
    "version-name": "2.0.0",
    "version-code": 2,
    "uuid": str(uuid.uuid4()),
    "validity": {"not-before": now, "not-after": now + 365 * 24 * 3600},
    "type": "debug",
    "bundle-info": {
        "developer-id": "OpenHarmony",
        "development-certificate": leaf,
        "bundle-name": os.environ["BUNDLE"],
        "apl": "normal",
        "app-feature": "hos_normal_app",
    },
    "acls": {"allowed-acls": []},
    "permissions": {"restricted-permissions": []},
    "debug-info": {
        "device-ids": [os.environ["UDID"]],
        "device-id-type": "udid",
    },
    "issuer": "pki_internal",
}
(sign / "unsigned-profile.json").write_text(json.dumps(profile, indent=2) + "\n")
PY

java -jar "$JAR" sign-profile -mode localSign \
  -keyAlias "openharmony application profile debug" -keyPwd "$SDK_PASS" \
  -profileCertFile "$LIB/OpenHarmonyProfileDebug.pem" \
  -inFile "$SIGN_DIR/unsigned-profile.json" \
  -signAlg SHA256withECDSA \
  -keystoreFile "$SDK_KS" -keystorePwd "$SDK_PASS" \
  -outFile "$SIGN_DIR/flclash-debug.p7b"

java -jar "$JAR" verify-profile \
  -inFile "$SIGN_DIR/flclash-debug.p7b" \
  -outFile "$SIGN_DIR/verified.json"
```

`verified.json` 里 `verifiedPassed` 应为 `true`，`bundle-name` 应是 `com.follow.clash`。

然后写 `ohos/signing.local.json`。这个文件被 git 忽略。路径相对 `ohos/`，也可以写绝对路径。`device` 必须是 `hdc list targets` 的那一行。构建拷贝会按 `bundleName` 改包名，它必须和 Profile 里的包名相同。应用口令同时用于 keystore 和密钥别名。

```json
{
  "bundleName": "com.follow.clash",
  "certificate": "/绝对路径/flclash-chain.cer",
  "profile": "/绝对路径/flclash-debug.p7b",
  "keystore": "/绝对路径/flclash-debug.p12",
  "keyAlias": "flclash-debug",
  "passwordFile": "/绝对路径/password",
  "device": "192.168.x.x:端口"
}
```

`sign` 只签名，`install` 会先编译再签名再安装。`p12`、口令和 Profile 不要提交。

## 6. 编译和安装

无线调试先连上，确认状态是 Connected，再开始。编译要几十分钟，端口中途断了就得重新打开调试。

```bash
hdc tconn 192.168.x.x:端口
hdc list targets -v
```

只要未签名包：

```bash
dart tool/ohos.dart
```

或者 `make ohos`。要 HAP 文件则：

```bash
make ohos ARGS='build hap --release --no-codesign'
```

签名并装到 `device` 那一行：

```bash
dart tool/ohos.dart install
```

成功时 hvigor 结束处有 `Built build/ohos/hap/entry-default-unsigned.hap`，接着 `sign-app success`、`verify-app success`，`hdc` 输出里有 `successfully`。装好的包名是 `signing.local.json` 里的 `bundleName`。

未签名包在构建树里的路径：

```text
build/ohos/tree/ohos/entry/build/default/outputs/default/entry-default-unsigned.hap
```

签名结果在同目录的 `entry-default-signed.hap`。装过一次之后如果只是调试端口变了，改 `device` 再对这个已签名文件执行 `hdc -t <device> install -r <signed.hap>`，不用重编。

## 卡住或失败时对照

**日志停在 `Running Hvigor task assembleHap...`。** 第一次多半在链接 `concord_ohos`。这一步是单线程全量 LTO，`rustc` 会占满一个核很久。用 `ps` 看到 `rustc --crate-name concord_ohos` 还在跑就别停。

**`TargetPlatform` 没有覆盖 `TargetPlatform.ohos`。** 出在 `plugins/prism_ui/lib/drag_back.dart`。鸿蒙构建会打补丁，把 `ohos` 跟 Android 放在同一个分支。确认拉到了 `25f33c8a`。其它平台的源码不要改，那个枚举值只存在于鸿蒙移植。

**`File modified during build. Build must be rerun.`** 和上面的枚举错误一起出现过。补丁就位后原样再跑一次安装命令。

**`Checked` 之后报某个 `.so` 链接了桌面 Linux。** 说明 Rust 没用 `aarch64-unknown-linux-ohos`，或者用了系统 gcc。把第 3 节的目标装上再编。脚本会拒绝把这种库当成鸿蒙后端。

**`hdc install` 一直没输出，文件读指针停在 0。** 同一个设备上还有别的 `hdc shell` 占着通道。不要在安装期间开保活 shell。停掉那个 shell 再装。

**`Connect failed`，`hdc list targets` 显示 Offline，地址 ping 不通。** 无线调试端口关了。在手机上重新打开，用新的 `IP:端口` 执行 `hdc tconn`。`hdc kill` 之后也要重新 `tconn`。已签名的 HAP 还在，不用重编。

**用 USB 时 `hdc list targets` 是空的。** 这台机器的 `51-harmonyos.rules` 只匹配华为 `12d1`，而且没有装进 `/etc/udev/rules.d`。无线调试不需要它。

**安装被拒绝，签名本身是成功的。** Profile 里的 UDID 不是这台手机。用 `hdc shell bm get --udid` 的结果重做第 5 节里的 Profile，密钥和 `flclash-chain.cer` 不用重做。

**`lib/l10n/l10n.dart` 被改写。** 鸿蒙 Flutter 跑本地化生成时，会把 `GlobalMaterialLocalizations.delegates` 展开成三条 delegate。这是生成结果，不要提交。
