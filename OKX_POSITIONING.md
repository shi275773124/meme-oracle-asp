# Meme Oracle ASP — OKX.AI Genesis Hackathon 定位

> Fork of [SicariusGuard](https://github.com/Chronolapse411/sicarius-guard) (MIT, v1.1.0) with 4 differentiating edges for the OKX.AI marketplace. Upstream 12-layer Solana token safety engine is preserved unchanged; this fork adds marketplace compliance, a new bundle-detection endpoint, bilingual verdicts, and an OKX x402 payment rail.

> Deadline: 2026-07-18 08:00 CST (建议 7/13 前提交留审核 buffer)

## 定位单句

**Meme Oracle 是 OKX.AI marketplace 上唯一带「狙击捆绑检测 + 中英文双语 verdict」的 Solana meme-token 安全 ASP — 其他 agent 在跟单 meme 之前，通过 OKX APP/x402 付费调用 `/v1/bundle-detect`，识别 deployer 是否用关联钱包制造虚假活跃度，避免被 bundle sniping 套牢。**

## 上游 vs 本 fork 差异

| 维度 | 上游 SicariusGuard v1.1.0 | 本 fork (meme-oracle-asp) |
|------|---------------------------|---------------------------|
| 12-layer token safety | ✅ | ✅ 不动 |
| Deployer portfolio recon | ✅ (566 行) | ✅ 不动 |
| x402 支付层 | SOL only | ✅ 双模式：OKX USD₮0 on X Layer / SOL fallback |
| `/manifest` OKX 标准 | ❌ | ✅ Edge 1 |
| `/v1/bundle-detect/:mint` | ❌ | ✅ Edge 2 — 独立模块 `okx-asp.ts` |
| 中英文双语 verdict | ❌ (英文 only) | ✅ Edge 3 — `bilingualSummary()` |
| OKX marketplace listing | ❌ | ✅ Edge 4 — manifest + health |

## 4 大 Edge（差异化点）

### Edge 1 — OKX marketplace /manifest endpoint

`GET /manifest` 返回 OKX.AI marketplace 标准的 ASP metadata：name / version / capabilities / endpoints / payment config / tags。Agent 在 OKX.AI marketplace 搜索时直接被命中。

### Edge 2 — /v1/bundle-detect/:mint（核心 edge）

**痛点**：Solana meme launch 上「bundle sniping」是真金白银的痛点。Deployer 在 launch 同一秒用一组关联钱包（同一 funder）买入，制造虚假活跃度，吸引散户接盘后砸盘。原版 SicariusGuard 的 `deployer_recon.ts` 只看 deployer 自己的 portfolio，**不看 token launch 后第一秒谁在买**。

**实现**（`src/api/okx-asp.ts`）：
1. 取 mint 的前 25 笔交易（Helius getSignaturesForAddress）
2. 解析前 10 笔确认交易，提取 unique buyer wallets
3. 对每个 buyer 检查：是否被 deployer 1-hop 资助过 / 是否在 launch 5 秒内买入
4. bundleScore = suspect / total * 100，verdict CLEAN / SUSPICIOUS / BUNDLE_DETECTED

**Cost**：~5-10 Helius credits/call（Developer plan 免费额度内）

### Edge 3 — 中英文双语 verdict

OKX 主要服务中文用户，但也有海外用户。所有 verdict/summary 双字段返回：

```json
{
  "verdict": "BUNDLE_DETECTED",
  "summary": {
    "zh": "判定：捆绑狙击检测命中（风险评分 75/100）...",
    "en": "Verdict: Bundle Detected (risk score 75/100)..."
  }
}
```

### Edge 4 — OKX x402 双模式

`/manifest` 中的 `payment` 字段：
- 当 `OKX_API_KEY` 设置时：`protocol=okx-app-x402, network=eip155:196, asset=USD₮0`
- 否则：`stub_mode=true`，回退到上游 SOL x402

这允许本地 dev 无 OKX 凭证也能跑 demo，生产部署切真 verify。

## Endpoint 价目表（OKX marketplace 上挂的）

| Endpoint | Price (USD₮0) | 描述 |
|----------|--------------|------|
| `POST /v1/check` | 0.15 | 5-layer rug analysis |
| `POST /v1/scan` | 0.30 | 12-layer full scan + bundle detect |
| `POST /v1/honeypot` | 0.07 | Jupiter sell simulation |
| `POST /v1/holders` | 0.07 | Holder concentration |
| `GET /v1/bundle-detect/:mint` | **0.20** | **Edge — coordinated sniper-bundler detection** |
| `GET /v1/deployer/:addr` | 0.15 | Deployer recidivism dossier |
| `GET /v1/nft-check/:mint` | 0.15 | NFT safety (ME + DAS) |

## 部署

```bash
# 1. 安装依赖
npm install

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env 设置 HELIUS_RPC_URL, OKX_PAY_TO, OKX_API_KEY 等

# 3. 编译
npm run build

# 4. 启动
npm start
# → http://0.0.0.0:3400
# → /manifest, /health, /okx-health, /v1/bundle-detect/:mint
```

## Demo 脚本（黑客松 1-3 min video）

1. **0:00-0:15** — 跑一个 meme token 的 `/v1/check`，显示 verdict SAFE/CAUTION/DANGER
2. **0:15-0:45** — 调 `/v1/bundle-detect/:mint` 显示同一 token 的 bundle sniping 评分，中英文双语 summary
3. **0:45-1:15** — 调 `/manifest` 显示 OKX marketplace 列表信息
4. **1:15-1:30** — 旁白：「这是 OKX.AI marketplace 上唯一带 bundle sniping 检测 + 中英文 verdict 的 meme-token 安全 ASP」

## License

MIT — 继承自上游 SicariusGuard。
