# Persona · 妙妙屋 X

[Clash / Mihomo V3 模板](MMWX/Persona.yaml) · [妙妙屋 X 模板文档](https://miaomiaowux.com/docs/templates/) · [Ordo 规则目录](https://ordo.q9m3.com/)

1. 在「系统设置 → 功能」启用新模板系统，选择 V3。
2. 打开「模板管理」，选择 Clash，创建模板并从链接导入，命名为 Persona。

```text
https://raw.githubusercontent.com/Noctordo/Persona/mmwx/MMWX/Persona.yaml
```

3. 在预览中确认节点、代理组和 21 个规则提供方。若无法访问 GitHub Raw，可下载 YAML 上传。
4. 在「订阅管理」的「V3 模板」列绑定 Persona。绑定将替换原订阅的规则配置，建议先用测试订阅。客户端使用妙妙屋 X 生成的订阅链接。

节点和代理集合由妙妙屋 X 注入。无需在模板中填写机场地址。按节点名匹配香港、日本、新加坡、美国和台湾。多个机场共用地区组，未匹配的节点归入「其他地区」，「全部节点」保留完整列表。不同机场有同名节点时，请在订阅源设置不同的名称前缀，避免使用地区缩写作为机场前缀。流媒体首选美国测速组，也可改选「节点选择」。从链接导入后，仓库更新时请检查并更新已保存的模板。

## 来源

基于 [Persona dev](https://github.com/Noctordo/Persona/tree/dev) 的 Mihomo 配置改写，源自 [yyhhyyyyyy/selfproxy](https://github.com/yyhhyyyyyy/selfproxy)。保留 Fake IP、TUN 设置、分流顺序与 Ordo 规则地址。原客户端文件仍在原目录。仅 MMWX/Persona.yaml 用于 V3 导入。

main 保留 GitHub 原生同步，dev 维护个人配置，mmwx 单独维护本模板。
