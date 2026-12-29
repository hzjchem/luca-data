# guasstasp's LUCA data · 行星水、深地挥发分、矿物水岩反应与生命的化学起源科研数据库 (R9.0 AI-Ready Edition)

🌐 **线上公网访问（GitHub Pages）**：https://hzjchem.github.io/luca-data/

本站点是一个**纯前端、无后端、遵循 MLCommons Croissant 1.0 标准且可完全离线运行**的跨尺度 AI for Science 科研数据库网站，围绕“**水如何进入一颗行星、储存在矿物晶格、驱动蛇纹石化水岩反应并孕育前生物分子**”构建。系统融合了全球海底热液空间分布、0–1000 Ma GPlates 全球板块重建、喷口流体化学与块状硫化物、地球深部矿物与熔体挥发分大库、64 种地幔/俯冲带/热液矿物三维实测晶胞（COD CIF，不含沸石）、矿物–熔体挥发分分配系数与氢晶格扩散动力学、65 种生命起源核心前生物分子化学信息学图谱（PubChem 核碱基/氨基酸/rTCA 中间体）、多体系稳定与团簇同位素、太阳系与 JWST 系外行星大气挥发分光谱基准，以及基于 `TabPFN-v2`（*Nature* 2025）、`TabICL-v2`（2026）与 `CHGNet` 三维晶体图预训练大模型的物理状态方程残差微调基准（`PhysCrystal-TabPFN★` / `Thermo-TabPFN★`）。视觉配色遵循 *Science* (2026, `10.1126/science.adt3130`) 学术色彩体系。

## 一、数据底座、来源与许可证

因合并使用了 InterRidge v3.4（CC-BY-NC-SA-4.0），本派生数据库整体适用 **CC-BY-NC-SA-4.0（署名-非商业-相同方式共享）**，仅供非商业学术科研与教学使用。完整文件清单与 SHA-256 哈希见 `data/sources.json`。

| 数据源 | 版本 / 年份 | 数据规模 | 许可证 | DOI / 来源 |
| :--- | :--- | :--- | :--- | :--- |
| InterRidge Global Vent Fields | v3.4 (2020-03-25) | 721 个全球热液区（含 328 个官方热液生物群落注记） | CC-BY-NC-SA-4.0 | `10.1594/PANGAEA.917894` |
| MARHYS Database | 4.0 (2024-10-14) | 6,788 合并样品 + 8,618 未合并记录 + 8,580 原始/检出限记录（2,252 BDL）+ 1,833 合并日志 + 388 篇文献 | CC-BY-4.0 | `10.1594/PANGAEA.972999` |
| USGS SMS-MetalML | v1.1 (2026-09) | 1,968 条实测海底块状硫化物矿床样品（65 个匹配热液区）+ 125 条引用 | Public Domain / CC0 | `10.5066/P13PYBJL` |
| PANGAEA · Mozgova et al. | 2005 / 2012 | 43 条 Rainbow / Logatchev-1 超基性硫化物微区电子探针实测（Fe–Cu–Zn–Ni–Co–S） | CC-BY-3.0 | `10.1594/PANGAEA.787200` |
| Zenodo · Sevgen et al. | 2025 | Rainbow / Broken Spur / Lost City 流体观测表 + PyGCC 混合模拟对照曲线 | CC-BY-4.0 | `10.5281/zenodo.15099258` |
| GPlates MERDITH2021 Full-Plate Model | 2021 (13 地质时期) | 0–1000 Ma 古海岸线、古洋中脊/俯冲带板块边界 + 20 处蛇纹石化/蛇绿岩/太古宙绿岩带迁移轨迹 | CC-BY-4.0 | `10.1016/j.earscirev.2020.103477` |
| PANGAEA · IODP Expedition 357 | 2016–2017 (11 钻孔) | Lost City 基底亚特兰蒂斯地块 19 条全岩主微量化学 + 19 条地下微生物细胞丰度 | CC-BY-3.0 | `10.14379/iodp.pr.357.2016` |
| OpenAlex 全球学术文献强相关库 | 2026-12 | 975 篇强相关核心论文（含多热液区角色关联、蛇纹石化实验与水岩–金属耦合核心文献） | CC0 1.0 | `api.openalex.org` |
| 大规模多源外部开放数据库（本轮新增） | 2009–2026 (11 套) | Barnes 2022 全球橄榄石 (27,893) + 区域天然氢 (3,225) + 阿曼莫霍面 LA-ICP-MS (2,279) + Cutts 蛇纹岩 (452) + USGS MINER (163) + 洋底/ODP209 蛇纹岩 (358) + Lang24 Cayman HOG (86) + Klevenz11 颗粒态 (47) + PlumeRaiders pFe–H₂ (22) + Schwarzenbach21 微区 (251) + Sánchez Mora22 MOR/LS (802) + 阿曼强碱泉/IODP357 团簇 (544) | CC-BY-4.0 / CC-BY-3.0 / Public Domain | Zenodo / PANGAEA / USGS ScienceBase |
| 公开专利文献强相关库 | 2026-12 | 42 项核验公开专利（蛇纹石化产氢固碳、地质氢、深海气密采样器、高压生物反应器与 SMS 矿床） | 公共领域政府专利文献 | `patents.google.com` |
| Peter Bird PB2002 Plate Boundaries | 2003 (`fraxen/tectonicplates`) | 1,687 条洋中脊 / 海沟 / 转换断层矢量线 | ODC-By 1.0 | `10.1029/2001GC000252` |
| Natural Earth Land & Bathymetry | 50m / 10m | 陆地海岸线 + 200m / 2000m / 6000m / 8000m 深海等深线 | Public Domain | `naturalearthdata.com` |
| R9.0 跨尺度扩展与 AI4S 预训练基准层 | 2026.12.R9 | 64 种 COD 三维矿物晶胞 CIF + 34 组矿物–熔体分配系数 + 16 组氢扩散动力学 + 65 种 PubChem 前生物分子图谱 (3,799 条有机实测) + 58,940 条岩石挥发分主库 + 142,687 条同位素主库 + 9,948 张原文献表 + 129,274 唯一 DOI + 9 颗 JWST 系外大气光谱基准 + 1,000 条分层随机抽样质检审计 + Croissant 1.0 元数据 | CC-BY-NC-SA-4.0 / CC-BY-4.0 | COD / PubChem / PANGAEA / EuropePMC / Zenodo / NASA |

## 二、目录结构

- `site/`：可直接部署的纯静态站点（入口 `index.html` + `data/manifest.json` + 30 个分块 gzip JSON 数据包）
- `src/`：模块化前端源码（`styles.css`、`core.js`、`map.js`、`paleo.js`、`star.js`、`charts.js`、`minerals_bio.js`、`coupling.js`、`ml.js`、`dialogs.js`、`views.js`、`offline.js`、`app.js`）
- `scripts/`：可复现的 Python ETL、板块重建、专题层构建、核验与打包脚本（含 `build_research_layers.py`、`curate_literature_links.py`、`deploy_github_pages.py`）
- `ml_analysis/`：可解释机器学习建模脚本（含按热液区留出交叉验证与 `task_f_h2_fe_coupling.py` 敏感性检验）
- `data/`：标准中间 JSON 与 UTF-8 BOM CSV（含 `census_serpentinization.csv`、`match_review.csv`）
- `docs/`：字段字典（`field_dictionary.md`）、审计报告（`audit_coupling_report.md`）与部署说明（`DEPLOY.md`）
- `raw/`：只读归档的官方原始文件

## 三、本地运行与数据更新流程

### 1. 本地预览
```powershell
cd d:\antigravity\serpentine\site
python -m http.server 8421
```
在浏览器打开 `http://127.0.0.1:8421/`；或点击网站顶栏「下载离线版」获取 ZIP，解压后直接双击 `luca-offline/index.html` 即可完全离线运行。

### 2. 当上游数据库发布新版本时如何更新
1. 将新版官方文件放入 `raw/` 目录并更新文件名；
2. 依次运行全量构建、专题层与机器学习建模、核对与打包脚本：
```powershell
python scripts/build_core.py
python scripts/build_extended_marhys.py
python scripts/curate_literature_links.py
python scripts/build_research_layers.py
python ml_analysis/models/task_f_h2_fe_coupling.py
python scripts/build_geo_and_docs.py
python scripts/verify_data.py
python scripts/package_site_data.py
python scripts/assemble_site.py
```
3. 确认 `verify_data.py` 输出 `TOTAL AUDIT ERRORS: 0` 后，运行 `python scripts/deploy_github_pages.py` 发布至 GitHub Pages。
