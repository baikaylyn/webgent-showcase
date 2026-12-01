<h1 align="center">WebGent</h1>

<p align="center"><sub>原「流量监控器 · 联通版」</sub></p>

<p align="center">把联通套餐的通用流量、定向流量与用量趋势放在一块面板里看。</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-macOS-lightgrey">
  <img alt="version" src="https://img.shields.io/badge/version-1.2.10-blue">
  <img alt="license" src="https://img.shields.io/badge/license-Proprietary-red">
</p>

> 本仓库仅用于产品展示与问题反馈，**不包含源代码与安装包**。

---

## 是什么

WebGent（原流量监控器）是一个本机桌面工具，面向联通套餐：把通用流量、定向流量与近期用量趋势汇总到一处，免得反复打开运营商页面查。设置页可直接点「获取验证码」收短信；手机号与验证码输入在 Tool 窗口下可正常录入，openid 入口保留。

## 功能

- 套餐流量与剩余额度一眼可见
- 菜单栏三横条状态图标，蓝 / 青 / 紫分别对应通用、其他、定向流量，彩色段表现用量与流光
- 定向流量按目标域名白名单判定，区分通用与定向消耗
- 用量趋势按时间展示，便于发现异常消耗
- 账号凭据只保存在本机；用量查询仅通过联通接口完成

## 当前版本

1.2.10 安装版。源码已完成模块化拆分，并配有语法、单测、模块依赖与无凭据路径四段自检（39 项单测）。

## 已知限制

- 联通定向流量依赖目标域名白名单，名单外的流量不计入定向
- 配套的自建网盘方案尚未落地

## 界面

当前展示仓暂无截图；后续补充实机图时只放应用窗口本身，不含桌面与其他应用，涉及账号的信息一律打码。

## 版本记录

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可与反馈

见 [LICENSE](LICENSE)。这是专有软件，不是开源项目；功能建议与问题请通过 Issues 反馈。
