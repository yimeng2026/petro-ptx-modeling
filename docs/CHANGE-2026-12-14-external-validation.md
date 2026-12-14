# petro-ptx-modeling — 证据升级说明 (v1 → v2)

## 结论
PtL 合成燃料(e-fuel)平准成本模型:输入已**文献溯源**,但诚实判定 **维持 `numerically_reproduced`(第4级)**,
**未**达到 `externally_validated`。模型结构性低估全成本,与厂级 PtL 基准不可比。

## 改了什么
- `data/params.example.json`:uniform 区间 → 权威来源 + 新增 `_sources`:
  - `elec_price_eur_per_MWh`: 25–80 — IRENA RPGC 2024 + Green Chem 2025
  - `efuel_eff_kWh_per_kg`: 13–20 — IEA GHR/e-Fuels Outlook 2024(PtL 电力强度)
  - `electrolyzer_capex_eur_per_kW`: 400–1300 — IEA GHR 2024(ALK/PEM 堆成本)
  - `co2_cost_eur_per_t`: 30–100 — Clean Energy 2026 点源捕集
  - `capacity_factor`: 0.30–0.55(base 0.40)、`discount_rate`: 0.08、`co2_per_kg_fuel_t`: 3.0
- tools 脚本:键名未变,**未改公式结构**。
- 新增 `evidence/PETRO-PTX-LCOX-0002.evidence.json`。

## 为什么维持第4级(诚实说明)
- **独立基准**:EASA《ReFuelEU Aviation 年报》合成航空燃料生产价 **~EUR 7,520/t = 7.52 EUR/kg**
  (对照化石航油 640、SAF 1,925/t);DLR/行业 PtL **EUR 4–8/kg**;2030 乐观目标 ~2.4–6/kg。
- **交叉核对**:模型 p50 = **1.05 EUR/kg**,远低于带 [4, 8](约 −74%),更低于乐观目标 → 明显越界。
- **根因(结构性)**:`kg_per_year = 1000/eff*hours` 把每 kW 年产量放大约 1000×,使
  `(capex*af+capex*opex)/kg_per_year ≈ 0.0005 EUR/kg`(CAPEX 摊提近乎消失);模型退化为仅“电费 + 碳成本”。
  真实 PtL 成本被电解槽/费托合成/空分等 CAPEX 主导,故该简化脚手架的 p50 不能与全成本基准对齐。
  按规范“p50 越界 → 保持第4级”,不假称外部验证。

## 机器可复核
- MC (lcox.py) p50 = **1.05** (p10 0.68 / p90 1.47)
- Halton 第二实现 p50 = 1.048 → **rel_dev = 0.0019 ≤ 5%**
- params sha256=`b72ca8aa…`, tool sha256=`e2e16424…`(见 evidence 全文)
- verdict = **numerically_reproduced**(维持);externalValidation.verdict = out_of_band

## 复现
```
python tools/lcox.py
python tools/repro_independent.py
```
(Windows:跑前 `$env:PYTHONPATH=""`;`lcox.py` 打印含 €/中文,需 `PYTHONIOENCODING=utf-8`。)

## 未执行
- git commit/push/PR、registry status 更新、Zenodo 发布(由主控统一处理)
