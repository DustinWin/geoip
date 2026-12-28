# 一、 文件说明
## 1. 规则集文件类型
① 重构上游项目 [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)，生成供下游项目 [DustinWin/ruleset_geodata](https://github.com/DustinWin/ruleset_geodata) 使用的 IP 数据源文件  
② 数据源文件为 [mihomo 内核](https://github.com/MetaCubeX/mihomo) rule-set 规则集文件（.list 格式），包含：`IP-ASN`、`IP-CIDR` 和 `IP-CIDR6` 规则类型，配置 `behavior: classical` 和 `format: text` 后可直接使用  
③ mihomo 内核 geodata 规则集文件，包括：geoip.dat、Country.mmdb、geoip.metadb 和 ASN.mmdb 等  
④ [ShellCrash](https://github.com/juewuy/ShellCrash) 中 CN_IP 绕过内核所需文件，包括：cn_ipv4.txt 和 cn_ipv6.txt，适用于开启“过滤 CN_IP(4&6) 列表”的使用场景，分别用于替换 *"\${CRASHDIR}/cn_ip.txt"* 和 *"\${CRASHDIR}/cn_ipv6.txt"* 文件；源采用 [gaoyifan/china-operator-ip/china.txt](https://github.com/gaoyifan/china-operator-ip/blob/ip-lists/china.txt) 和[苍狼山庄/IPNetDB/all_cn.txt](https://ispip.clang.cn/all_cn.txt) 以及 [gaoyifan/china-operator-ip/china6.txt](https://github.com/gaoyifan/china-operator-ip/blob/ip-lists/china6.txt) 和[苍狼山庄/IPNetDB/all_cn_ipv6.txt](https://ispip.clang.cn/all_cn_ipv6.txt) 组合
## 2. 数据源
① 每天凌晨 2 点（北京时间 UTC+8）自动构建，根据 [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip) 进行深度定制，可点击查看包含的 [IP 段列表](https://github.com/DustinWin/geoip/tree/ips)  
② `geoip,private,🔒 私有网络` & `privateip.list` 源采用 [DustinWin/geoip/config.json](https://github.com/DustinWin/geoip/blob/master/config.json) 中的 `input.type:private`  
③ `geoip,cn,🀄️ 国内 IP` & `cnip.list` & `cn-asn.list` 源采用 [gaoyifan/china-operator-ip/china-rir46.txt](https://github.com/gaoyifan/china-operator-ip/blob/ip-lists/china-rir46.txt)、[苍狼山庄/IPNetDB/all_cn_ipv46.txt](https://ispip.clang.cn/all_cn_ipv46.txt) 和 [missuo/ASN-China](https://github.com/missuo/ASN-China/blob/main/ASN.China.list) 组合  
④ `geoip,telegram,📲 电报消息` & `telegramip.list` & `telegram-asn.list` 源采用 [GeoLite2-ASN-CSV/Telegram](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) 和 [Telegram IP 段](https://core.telegram.org/resources/cidr.txt)组合  
⑤ `geoip,netflix,🎥 奈飞视频` & `netflixip.list` & `netflix-asn.list` 源采用 [GeoLite2-ASN-CSV/Netflix](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data)
# 二、 文件下载
**规则集文件包含的规则和下载地址对应关系如下表：**
<table>
  <tr>
    <td><b>规则集文件名称</b></td>
    <td align="center"><b>包含规则</b></td>
    <td><b>GitHub 源</b></td>
    <td><b>jsDelivr 源</b></td>
    <td><b>GitHub Proxy 源</b></td>
  </tr>
  <tr>
    <td>geoip-all.dat</td>
    <td rowspan="3" align="center"><a href="https://github.com/Loyalsoldier/geoip/tree/release/text">点此查看</a></td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-all.dat">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip-all.dat">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-all.dat">点此下载</a></td>
  </tr>
  <tr>
    <td>Country-all.mmdb</td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-all.mmdb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country-all.mmdb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-all.mmdb">点此下载</a></td>
  </tr>
  <tr>
    <td>geoip-all.metadb</td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-all.metadb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip-all.metadb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-all.metadb">点此下载</a></td>
  </tr>
  <tr>
    <td>Country-ASN-all.mmdb</td>
    <td><code>cloudflare</code></del>、<code>cloudfront</code>、<code>facebook</code>、<code>fastly</code>、<code>google</code>、<code>netflix</code>、<code>telegram</code>、<code>twitter</code> 和 <code>tor</code></td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-ASN-all.mmdb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country-ASN-all.mmdb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-ASN-all.mmdb">点此下载</a></td>
  </tr>
  <tr>
    <td>GeoLite2-ASN.mmdb</td>
    <td align="center"><a href="https://github.com/Loyalsoldier/geoip/blob/release/GeoLite2-ASN-CSV.zip">点此查看</a></td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/GeoLite2-ASN.mmdb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/GeoLite2-ASN.mmdb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/GeoLite2-ASN.mmdb">点此下载</a></td>
  </tr>
  <tr>
    <td>geoip.dat</td>
    <td rowspan="3"><code>private</code>、<code>cn</code>、<code>telegram</code> 和 <code>netflix</code></td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip.dat">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip.dat">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip.dat">点此下载</a></td>
  </tr>
  <tr>
    <td>Country.mmdb</td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country.mmdb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country.mmdb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country.mmdb">点此下载</a></td>
  </tr>
  <tr>
    <td>geoip.metadb</td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip.metadb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip.metadb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip.metadb">点此下载</a></td>
  </tr>
  <tr>
    <td>geoip-lite.dat</td>
    <td rowspan="3"><code>private</code>、<code>cn</code>、<code>telegram</code> 和 <del><code>netflix</code></del></td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-lite.dat">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip-lite.dat">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-lite.dat">点此下载</a></td>
  </tr>
  <tr>
    <td>Country-lite.mmdb</td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-lite.mmdb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country-lite.mmdb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-lite.mmdb">点此下载</a></td>
  </tr>
  <tr>
    <td>geoip-lite.metadb</td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-lite.metadb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip-lite.metadb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/geoip-lite.metadb">点此下载</a></td>
  </tr>
  <tr>
    <td>Country-ASN.mmdb</td>
    <td><code>telegram</code> 和 <code>netflix</code>，具体可<a href="https://github.com/DustinWin/geoip/blob/master/asn.csv">点此查看</a></td>
    <td><a href="https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-ASN.mmdb">点此下载</a></td>
    <td><a href="https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country-ASN.mmdb">点此下载</a></td>
    <td><a href="https://gh-proxy.com/https://github.com/DustinWin/geoip/releases/download/mihomo-geodata/Country-ASN.mmdb">点此下载</a></td>
  </tr>
</table>

# 三、 文件导入
## 1. 导入 Linux 端（以 ShellCrash 导入 geoip.dat、Country.mmdb、geoip.metadb 和 ASN.mmdb 为例）
连接 SSH 后执行如下命令：
```shell
curl -fo "${CRASHDIR}/GeoIP.dat" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip.dat
curl -fo "${CRASHDIR}/Country.mmdb" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country.mmdb
curl -fo "${CRASHDIR}/geoip.metadb" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip.metadb
curl -fo "${CRASHDIR}/ASN.mmdb" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/GeoLite2-ASN.mmdb
"${CRASHDIR}/start.sh" restart
```
## 2. 导入 Windows 端（以 [Clash Verge](https://github.com/clash-verge-rev/clash-verge-rev) 导入 geoip.dat、Country.mmdb、geoip.metadb 和 ASN.mmdb 为例）
以管理员身份运行 CMD，执行如下命令：
```shell
taskkill /f /t /im "Clash Verge*"
taskkill /f /t /im Clash-Verge*
taskkill /f /t /im clash-meta*
curl -fo "%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\geoip.dat" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip.dat
curl -fo "%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\Country.mmdb" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country.mmdb
curl -fo "%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\geoip.metadb" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip.metadb
curl -fo "%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\ASN.mmdb" -L https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/GeoLite2-ASN.mmdb
pause
```
## 四、 文件使用（以 mihomo 内核为例）
- 注：以下只是节选，请酌情套用

```yaml
geodata-mode: true
geo-auto-update: true
geo-update-interval: 24
geox-url:
  geoip: "https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/geoip.dat"
  mmdb: "https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/Country.mmdb"
  asn: "https://cdn.jsdelivr.net/gh/DustinWin/geoip@mihomo-geodata/GeoLite2-ASN.mmdb"
```