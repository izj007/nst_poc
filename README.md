# NST POC 公开规则库

本仓库只托管 **POC 规则数据**，不托管任何源代码。源代码位于：
<https://github.com/izj007/nst_poc_source>

## 目录结构

```
nst_poc/
├── manifest.json        # 公开规则清单（扫描端同步入口）
├── revocations.json     # 撤销规则清单
├── templates/           # Nuclei 兼容 YAML 规则
│   ├── CVE-2026-38412.yaml
│   └── ...
└── README.md
```

## 规则格式

每条规则是 Nuclei 兼容 YAML，并额外包含 `sentinel` 元数据：

```yaml
id: CVE-2026-38412
info:
  name: Apache Tomcat 静态资源路径遍历版本指纹检测
  author: sentinel-sec
  severity: critical
  description: 只读版本指纹识别，不发送越权或破坏性载荷。
  remediation: 升级至安全版本并禁用默认示例路径。
  tags: [cve, middleware, tomcat, passive]
sentinel:
  schema-version: "1"
  version: 1.2.0
  status: published
  category: Middleware
  verification: passive      # passive | safe-active
  risk: low
  max-requests: 2
  timeout: 8s
  public-eligible: true
http:
  - method: GET
    path:
      - "{{BaseURL}}/"
    matchers:
      - type: word
        part: header
        words: ["Apache-Coyote"]
```

安全边界：

- 仅允许 `http`、`dns`、`ssl` 协议；
- 禁止 `code`、`file`、`javascript`、`headless`、`fuzzing`、`interactsh`；
- 禁止 DELETE、PUT、PATCH 等写操作；
- 规则必须来自授权测试场景，默认只做只读指纹与安全验证。

## manifest.json

```json
{
  "version": "v2026.12.09",
  "publishedAt": "2026-12-09T08:52:02Z",
  "signature": "ed25519-...",
  "rules": [
    {
      "id": "CVE-2026-38412",
      "name": "...",
      "severity": "critical",
      "category": "Middleware",
      "verification": "passive",
      "version": "1.2.0",
      "status": "published",
      "yamlContent": "id: CVE-2026-38412\n...",
      "sha256": "...",
      "publicEligible": true
    }
  ],
  "revokedIds": []
}
```

签名说明：

- 扫描端使用 Ed25519 校验 `rules` 数组的 JSON 字节。
- 当前演示清单的 `signature` 为 `ed25519-demo-...`，仅在扫描端开启 `allow-insecure-demo: true` 时可用。
- 生产环境请在情报端配置 `SENTINEL_MANIFEST_PRIVATE_KEY`，由发布流程生成真实签名，并在扫描端配置对应公钥 `POC.TrustedKeys`，同时关闭 `allow-insecure-demo`。

## 新增或更新规则

1. 在 `templates/` 新增或修改 YAML；
2. 计算文件 SHA256（真实 SHA-256，64 位十六进制）；
3. 更新 `manifest.json` 中对应 `rules[]` 的 `yamlContent`、`sha256`、`version`；
4. 更新清单 `version` 与 `publishedAt`；
5. 使用私钥重新签名 `rules` 数组并写入 `signature`；
6. 提交并推送。

## 撤销规则

在 `revocations.json` 的 `revoked` 数组中追加：

```json
{ "id": "CVE-2026-XXXX", "reason": "存在误报", "min_version": "1.0.0" }
```

并将该规则从 `manifest.json` 的 `rules` 中移除。扫描端同步后会把本地旧文件删除，并在界面提示撤销数量。

## 扫描端同步

扫描端默认清单地址：

```
https://raw.githubusercontent.com/izj007/nst_poc/main/manifest.json
```

可在设置中修改 `Update.ManifestURL` / `Update.ManifestMirror`，或使用 CLI：

```bash
nst poc update
```

## 免责声明

本仓库规则仅用于已获得合法书面授权的安全测试与自查场景。使用者应自行确认目标授权范围，并遵守当地法律法规。仓库维护者不对未授权使用造成的后果承担责任。
