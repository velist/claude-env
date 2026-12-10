# 故障案例簿

每条都是实测结论,不是推测。复现方法一并写下,方便下次直接验证。

## PayPal 打不开(转圈 / 无法访问此网站)

**症状**:浏览器和 iPad 都打不开 paypal.com,其他境外站点正常。

**判据**:
```sh
curl -sS -m 10 -o /dev/null -w 'code=%{http_code} tls=%{time_appconnect} total=%{time_total}\n' https://www.paypal.com/
```
经节点 `tls` 阶段超时(>10s);直连 0.3–0.4s 正常。说明是该节点到 PayPal 的握手被阻断,不是账号或 DNS 问题。

**处置**:加两条前置直连规则
```
DOMAIN-SUFFIX,paypal.com,DIRECT
DOMAIN-SUFFIX,paypalobjects.com,DIRECT
```

**副作用**:PayPal 会按出口 IP 跳地区页(国内直连会跳 `/cn/home`)。需要特定地区页时再单独讨论,不要为了地区把整站改回代理。

## iCloud 添加账户卡在 "Signing in..."

**判据**:直连下载 `https://appleid.apple.com/sign-in` 只有 ~20KB/s,5–13 秒且经常在 150–180KB 处 stall;走台湾节点稳定 1.7–2.2 秒,219KB 完整返回。认证页永远加载不完,所以一直转圈。

```sh
for i in 1 2 3; do curl -sS -m 20 -o /dev/null -w "%{http_code} %{time_total} %{size_download}\n" https://appleid.apple.com/sign-in; done
```

**处置**:把承载 Apple 域名的代理组从「直接连接」改为走代理组。Apple 域名全部经隧道后登录秒过。

**两个坑**:
- 卡死的 `AKAuthorizationRemoteViewService` 进程能存活数小时并让后续每次点击都复用它。用 `ps aux | grep AKAuthorizationRemoteViewService` 找 PID,`kill -9`。
- macOS 每个用户只允许一个 iCloud 主账号。第二个 Apple ID 只能加在「系统设置 → 你的名字 → 媒体与购买项目」,加到「互联网账户 → iCloud」会失败。

## 微信图片发不出去

**原因**:图片 CDN 走了代理,大文件被节点限速/重置。

**处置**:`qpic.cn`、`qlogo.cn`、`weixin.qq.com`、`wechat.com` 直连。若订阅自带 cn-domain 规则集,通常已覆盖,不必重复添加。

## "我的 IP 泄露了"

先分清三种情况,再动手:

1. **国内站点显示电信/联通 IP** —— 正常。`cn-domain`、`GeoIP,CN` 直连就是设计目标。
2. **境外回显显示国内 IP** —— 真泄露。看 `MATCH` 规则是否指向 DIRECT,或该域名被 `cn-domain` 误匹配。
3. **IPv6 / STUN 显示真实 IP** —— 真泄露。查全局 IPv6 地址、UDP 是否走代理。

本工具的 `audit` 会同时给出境外出口、CN 出口、IPv6 和 STUN 映射四项,直接对照即可,不要凭单个网页下结论。

### WebRTC 检测页显示国内真实 IP

**症状**:泄露检测页一边写"未发现真实 IP 泄露",一边在 WebRTC 区域列出你的电信/联通 IP。

**原因**:WebRTC 会同时向多个 STUN 服务器发 UDP 探测包,谁先回就用谁。国内 STUN(如 `stun.chat.bilibili.com`、`stun.hitv.com`、`stun.miwifi.com`)命中 `cn-domain` / `GeoIP,CN` 后走 DIRECT,对端看到的自然是你家的真实出口。所以"有时显示有时不显示",取决于检测站用了哪家 STUN。

**验证**:
```sh
# 国外 STUN 正常 → 节点 IP
# 国内 STUN 泄露 → 真实 IP
```
`audit` 的「国内 STUN 泄露」一项就是干这个的。

**处置**:在前置规则最上面加
```
DOMAIN-KEYWORD,stun,<代理组名>
DOMAIN-SUFFIX,stunprotocol.org,<代理组名>
```
代价:STUN 走代理后,浏览器视频通话会多一跳延迟;微信/腾讯会议若出现卡顿,把对应域名单独放回直连。

注意 `DOMAIN-KEYWORD,stun` 会顺带匹配 `student.*` 这类含 "stun" 的域名,介意的话换成 `DOMAIN-REGEX,^stun[0-9]*\.`。

## 系统 DNS 显示 114.114.114.114

不是泄露。TUN 的 `dns-hijack: any:53` 会把所有 53 端口查询接管到 mihomo,`dig` 也拿不到真实上游。判据只有两个:`enhanced-mode` 是否为 fake-ip、境外域名是否返回 `198.18.x.x`。

## 节点延迟好看但打不开

延迟由 provider 每 10 分钟健康检查得出,测的是 `generate_204`,不代表目标站点可用。遇到特定站点失败,用 `services` 单独测该站点的 TLS 时间,再决定是否给该域名单独分流。

## 家宽 IP 与机房 IP

判断方法:查节点出口 IP 的 ASN。家宽/ISP 段(如各地电信、有线电视宽带)风控上更像真人;小型机房 ASN 延迟更低,但更容易被判定为代理。

两者都能用,差别在容易被风控的站点(支付、订阅、账号注册)。这类场景优先选 ISP 段。

## 全局模式为什么不能用

全局会把微信、网银、国内 CDN 一起推过隧道:延迟上升、图片发不出、部分国内服务直接拒绝。规则模式 + 兜底指向代理组,效果等价于"境外全代理",副作用小得多。

## iPad 扫码导入完整配置

App Store 版 Clash for iOS 的扫码入口支持的不只是分享链接:

1. 配置 → 配置库 → ⊕ → 扫描二维码
2. 扫到 YAML 文本时会提示「这是 YAML 文本,不是配置链接」,点「移到文件」
3. 命名保存,启用即可,规则原样保留

纯节点分享码(vmess://)扫进去只有节点,不带规则,分流要重新配。

## 验证路径时别用错工具

- `curl --noproxy '*'`:走系统/TUN 路径,等同普通 App。
- `curl -x http://127.0.0.1:7897`:仍然按规则分流,不能拿来"指定某个节点";要换节点只能改组选择。

## 换订阅后策略为什么会全部失效

Clash Verge 的增强文件(merge / script / rules / proxies / groups)是**按订阅绑定**的,写在
`profiles.yaml` 里每个订阅的 `option` 下。换一套订阅会启用另一组增强文件,默认是空模板,
于是老订阅上积累的 DNS、STUN、支付站、微信直连规则全部不生效。

换订阅后的正确顺序:

1. 从 `profiles.yaml` 找到新订阅的 `option.merge / rules / groups` 对应的 uid。
2. 把老订阅增强文件里的策略搬过去,**同时替换分组名**(例如 `🔰国外流量` → `🛫 TAGSS`)。
3. 新订阅没有 proxy-provider 时,自建组不能用 `use:`,要列 `proxies:`(可先放主组再放具体节点)。
4. 离线合成一次(基础订阅 + merge 深合并 + prepend)校验分组/规则引用是否断链,再切过去。

## fake-ip-filter 里的 stun 通配会造成泄露

有些订阅在 `fake-ip-filter` 里写了 `stun.*.*` / `stun.*.*.*`。这会让 STUN 域名拿到真实解析结果,
即使加了 `DOMAIN-KEYWORD,stun,<代理组>` 也可能把真实 IP 报出去。搬策略时要把这两条通配删掉,
保留局域网、NTP、连通性探测和订阅自身的节点域名伪装项(如 `+.larkenterprise.net`)。

## 看门狗被抖动骗过去

旧逻辑要求"连续 3 轮全失败",而间歇性故障常常是 `all_failed → healthy → all_failed`,
计数每轮被清零,永远攒不到 3;日志里还会看到 `skipped_direct_path_unavailable`,
因为物理直连判据只认 `https://223.5.5.5/dns-query` 的裸 GET(返回 400,某些网络下直接超时)。

现在的判据:

- 15 分钟窗口内累计 3 次全失败,或状态翻转 6 次,即可触发,中间的好样本不再清零。
- 单侧异常(只有境外不通)仍然只记录,不动 TUN。
- 物理直连三级兜底:DoH 裸 GET → DoH JSON `/resolve` → ping 默认网关(排除 198.18.0.1)。
- 触发动作后立即清零计数并进入 10 分钟冷却,不会连续拆隧道。

## 用 PUT /configs 换订阅会关掉 TUN

mihomo 的 `PUT /configs {"payload": ...}` 是**整体重载**:payload 里没写 `tun.enable: true`,
重载后 TUN 就是关闭状态,表现为国内正常、境外全部超时(`curl` 返回 000)。

所以推送后必须立刻:

1. `GET /configs` 确认 `tun.enable`;
2. 若为 false,`PATCH /configs {"tun":{"enable":true,"stack":"gvisor","auto-route":true,
   "auto-detect-interface":true,"dns-hijack":["any:53"],"strict-route":true}}`;
3. 再测 google/baidu/claude 三条,才继续选组。

另外 payload 里的 `mixed-port` 要和当前运行时一致,否则系统代理端口会对不上。

## 引导 DNS 自循环会让新订阅一切就抖

有的订阅把 `proxy-server-nameserver` 写成 `udp://127.0.0.1:7874`(指回 mihomo 自己的 DNS 监听),
同时 `default-nameserver` 只有国内 plain IP。节点域名解析要问 DNS,DNS 又要先解析节点域名,
形成自循环;表现为切过去后间歇性全断。

搬策略时一并覆写:

```yaml
dns:
  default-nameserver: [223.5.5.5, 119.29.29.29]
  proxy-server-nameserver:
    - https://223.5.5.5/dns-query
    - https://223.6.6.6/dns-query
```

节点域名交给国内 DoH 引导,业务域名才走 `nameserver` 里的境外 DoH + `#代理组`。

## STUN 映射与出口 IP 同段不算泄露

不少机场的落地是 NAT 池:TCP 出口 `x.y.z.180`,UDP 映射 `x.y.z.186`。只要同 `/24`
且都不是国内真实 IP,就说明 UDP 走了代理。判据用「同出口段」而不是严格相等,
否则会把正常节点误判成 WebRTC 泄露。

## appleid 探测超时不等于打不开

`appleid.apple.com/sign-in` 是重型页面,TLS 0.4s 就握手成功、HTTP 200,但完整下载可能超过
10s 探测上限。`curl` 因超时返回非 0,不能据此判 FAIL;只要状态码是 2xx/3xx 就算可达,
慢只记 WARN。

## Verge 运行中会覆盖手改的配置文件

Clash Verge 应用活着时,`profiles.yaml` / `clash-verge.yaml` 由应用内存状态管理,
直接改文件会在它下一次写盘时被覆盖回去。持久化切换订阅必须走应用本身:
UI 点选订阅卡片(可用 computer-use),或先退出应用再改文件。
运行时 API(`PUT /configs`、`PUT /proxies/<组>`)只改内核,不落 Verge 的持久化状态。

## claude.ai 对 curl 永远 403

`claude.ai` 首页有 Cloudflare 人机验证(`cf-mitigated: challenge`,标题 Just a moment...),
任何节点上 curl 都是 403,这不代表节点被 Anthropic 封了。判断 Claude 可用性用
`claude.com`(200)和 `api.anthropic.com`(404 也是通)做旁证;首页 403 + challenge 头
应判「网络通,浏览器可过验证」。不要为这个 403 去轮询换节点。

## 个别节点 UDP 转发坏了,不是本机泄露

症状:STUN 全部超时(体检记 SKIP),但 TCP/HTTP 出口正常。定位方法:

1. 看内核 debug 日志(`GET /logs?level=debug`):若有
   `[UDP] ... match DomainKeyword(stun) using <组>[<节点>]`,说明 UDP 已进隧道,本机没漏。
2. 换 2-3 个其他国家节点复测 STUN:别的节点能返回映射、只有某国节点超时,
   就是该节点/落地不转发 UDP(例如某些 Cloudflare WARP 落地只收 TCP)。
3. 处置:换同国其他节点;都不行就换国家,或接受"该节点下浏览器关掉 WebRTC"。

不要在这种情况下动 TUN/DNS——本机分流是对的,改了反而引入真泄露。
另注意:STUN 超时是"探测不到",不等于"泄露";真正的泄露是 STUN 返回了你的真实 IP。

## 微信图片卡顿:订阅广告规则 REJECT 了微信 CDN

症状:微信主通道直连正常,但图片/视频/朋友圈缩略图加载慢或失败。
原因:机场订阅自带的广告过滤规则把微信的功能域名当广告 REJECT 了,典型的有
`apd-pcdnwx*.teg.tencent-cloud.net`(PCDN 加速)、`wxsnsdy*.wxs.qq.com`(朋友圈视频)、
`gvideo.qpic.cn`、`wximg.wxs.qq.com`。这些命中在 `DOMAIN-SUFFIX,qpic.cn,DIRECT` 之前。

处置:在增强 rules 的 prepend 里补 `DOMAIN-SUFFIX` 直连:
`wxs.qq.com`、`wxqcloud.qq.com.cn`、`teg.tencent-cloud.net`、`weixinbridge.com`、
`wxamedia.com`、`snwx.com`。不要用 `DOMAIN-SUFFIX,qq.com,DIRECT` 一刀切(会误伤邮箱等)。

验证:看 `/connections` 里微信域名的 chains 是否 DIRECT;curl 这些域名,
REJECT 表现为 SSL_ERROR_SYSCALL,修好后应返回 403/404(服务器可达)。
改完增强文件要在 Verge 里「重新激活订阅」,并注意重新激活可能重置代理组选择,需复核主组。

## 微信图片时好时坏:直连域名被境外 DNS 解析到海外 CDN

症状:直连规则都在、chains 也是 DIRECT,但图片 CDN(qlogo/qpic)时通时断,
curl 十次约两次 SSL 超时;换出口国家或过一段时间就"复发"。

根因:`nameserver` 全部走 `#代理组` 的境外 DoH 时,**直连域名也被境外解析**。
腾讯 CDN 按 DNS 来源调度,境外解析拿到的是海外节点(如 43.156.x / 101.32.x),
从国内直连这些海外 IP 又慢又丢包。国内 DoH 解析同一域名拿到的是省内节点(如 219.153.x),
毫秒级可达。内核 debug 日志里 `[DNS] cache hit ... A` 的 IP 段是判据。

处置:merge 里加 `nameserver-policy`,把微信/腾讯系和国内大站指回国内 DoH:

```yaml
dns:
  nameserver-policy:
    '+.qpic.cn,+.qlogo.cn,+.weixin.qq.com,+.wxs.qq.com,+.teg.tencent-cloud.net,...':
      - https://223.5.5.5/dns-query
      - https://doh.pub/dns-query
    'geosite:cn':
      - https://223.5.5.5/dns-query
      - https://doh.pub/dns-query
```

这不改变"境外域名经代理出口解析"的防泄露设计——只有本来就直连的域名用国内 DNS。
验证:连续 8-10 次 curl 图片 CDN,应全部 <0.2s;再看日志确认解析 IP 是国内段。

## Cloudflare 人机验证一直转圈

先分清两种情况:

1. **curl 拿 claude.ai 永远 403 + `cf-mitigated: challenge`**:这是 CF 对无 JS 客户端的
   正常拦截,不是故障,浏览器能过。不要据此换节点。
2. **浏览器里验证框转圈不出勾选**:多数是出口链路抖动——验证 iframe 要在几秒内完成
   多次往返,链路间歇 4-6s 延迟/丢包就会卡住。诊断:对
   `challenges.cloudflare.com/turnstile/v0/api.js` 连续 15-20 次采样,
   看失败率和延迟分布;再对 google generate_204 采样对照。

经验:同一机场不同落地质量差异极大(有的家宽落地 UDP 出口和 TCP 出口不在同一国家,
有的机房落地间歇丢包)。选"20 次采样 0 失败、延迟稳定"的节点,而不是 ping 最低的。
浏览器侧还可试:关掉 QUIC(chrome://flags)、换浏览器/无痕窗口排除扩展干扰。
若所有节点采样都抖,是本地物理网络或机场高峰拥塞,换时段/换网络再测。

## 购物站验证转圈:支付组与验证页走了不同出口

ellaixshop 这类站本身走「支付站」组,而 `challenges.cloudflare.com` 走主组。
两组指向不同节点时,商店页面和验证 iframe 的出口 IP 不同,CF 会反复要求验证甚至永远转圈。

处置顺序:

1. 把支付站组和主组**临时对齐到同一节点**再试购买;
2. 选节点要同时满足:商店域名 10 次采样 0 失败、turnstile 10 次 0 失败、STUN 与 HTTP 同段;
3. 实测某些"家宽"节点 TCP 出口在 TW 而 UDP 出口在别国(如 185.220.x),这种节点过不了
   严格校验,别选;机房节点若 NAT 池同段反而更稳。
4. 购买完成后可以把主组切回常用节点,支付组留在验证友好的节点。
