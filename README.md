# guasstasp's LUCA data · 深地水循环、热液蛇纹石化、关键成矿稀土与含油气盆地多场景 AI4S 科研数据库 (R11.0 Edition)

🌐 **线上公网访问（GitHub Pages）**：https://hzjchem.github.io/luca-data/

本站点是一个**纯前端、无后端、遵循 MLCommons Croissant 1.0 标准且可完全离线运行**的跨圈层 AI for Science 一体化地球与行星科学数据库平台。首页提供 **2D 全球多圈层构造地图（Path2D 批量加速）**与 **Three.js WebGL PBR + 自定义 GLSL 地球物理场着色器 3D 圈层剖面物理引擎（60 FPS 实时地幔热对流、结构水场、PREM 地震层析、外核液态铁镍氢磁流体发电对流与 GPU 实例化 2.2 万处三维空间点位）**同屏联动，贯通六大核心板块：**01 海底热液与蛇纹石化**、**02 深地挥发分与 126 种三维晶体库 (MACE-MP-0 + CHGNet)**、**03 行星与 JWST 寻水**、**04 全球 21,947 处成矿系统与 62,552 条稀土–挥发分共生大库**、**05 全球含油气盆地·142 井 238.2 万层测井·4,972 条源岩热解与 113,135 条油田富锂卤水库**、以及 **06 八大场景专模评测与 68 套 2024–2026 前沿 AI4S 大模型全景百科工作台**。视觉配色遵循 *Science* (2026, `10.1126/science.adt3130`) 学术色彩体系，并采用首屏轻量化与按需懒加载架构消除主线程阻塞。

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
| R10.0 全球成矿稀土共生库与含油气盆地测井源岩专模层 | 2026.12.R10 | 8,785 处成矿点 + 10,243 种 IMA 矿物 × 1,976 条 RRUFF 变价式 × 66 类共生模式（`PrabhuLab/GeoFM`）+ 9,320 条全镧系×挥发分 + 937 个含油气地质省/492 个 TPS（USGS DDS-60）+ 34 井测井 + 3,029 条 Rock-Eval | CC-BY-4.0 / Public Domain / MIT | USGS ScienceBase / GeoFM / Zenodo / SEG / Equinor |
| R11.0 海量扩容、WebGL 物理引擎与 2024–2026 大模型全景层 | 2026.12.R11 | **三维晶体库**：扩增至 **126 种**无沸石全圈层三维矿物（0–6,371 km，全算 `MACE-MP-0` 与 `CHGNet` 双等变势能）；**成矿与稀土**：扩增至 **21,947 处**全球矿床/矿山（含 USGS SACM/CMDB/MMDB/SaMiRA Albers 反投影）与 **62,552 条**实测全岩/矿石 `REE × (F, Cl, H₂O, CO₂, P₂O₅)`（含 4,300 条 `F+H₂O+REE` 三元共测）；**油气与卤水**：扩增至 **142 口油气井、2,382,199 条**实测测井层段（含挪威北海 FORCE-2020 全量 118 口 `.las` 井）、**4,972 条**多盆地 Rock-Eval 与 **113,135 条** USGS NPWGD v3.0 油田伴生水/富锂卤水；**AI4S 模型库**：实装评测 `MACE-MP-0`、`CHGNet`、`TabPFN-v2`、`TabICL-v2`、`TabM`、`RealMLP`、`FT-Transformer`、`PyTorch GATv2`、`1D-BiGRU-Attention` 并收录 **68 套** 2024–2026 前沿 AI4S 大模型全景百科 | CC-BY-4.0 / Public Domain / MIT / Apache-2.0 | USGS ScienceBase / Zenodo 4351156 / COD / Equinor |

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
