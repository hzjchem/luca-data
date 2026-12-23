# guasstasp's LUCA data · 全球海底热液与蛇纹石化数据库 (v5.0)

🌐 **线上公网访问（GitHub Pages）**：https://hzjchem.github.io/luca-data/

本站点是一个**纯前端、无后端、可完全离线运行**的学术科研数据库网站，面向海底热液、蛇纹石化与早期生命起源（LUCA）研究及后续机器学习分析，围绕**海底热液分布与构造、热液环境与流体化学、微生物与生命起源作用、矿床与矿物产物**四大核心支柱，整合全球海底热液空间分布、0–1000 Ma GPlates 全球板块重建与古地理演化、喷口流体化学（含未合并记录与检出限 BDL 原值）、海底块状硫化物矿床、IODP 357 蛇纹岩深海钻探、InterRidge 官方热液生物记录，以及经强相关初审和结构化摘要抽取的文献与专利知识库。

## 一、数据底座、版本与许可证

因合并使用了 InterRidge v3.4（CC-BY-NC-SA-4.0），本派生数据库整体适用 **CC-BY-NC-SA-4.0（署名-非商业-相同方式共享）**，仅供非商业学术科研与教学使用。完整文件清单与 SHA-256 哈希见 `data/sources.json`。

| 数据源 | 版本 | 数据规模 | 许可证 | DOI / 来源 |
| :--- | :--- | :--- | :--- | :--- |
| InterRidge Global Vent Fields | v3.4 (2020-03-25) | 721 个全球热液区（含 328 个官方热液生物群落注记） | CC-BY-NC-SA-4.0 | `10.1594/PANGAEA.917894` |
| MARHYS Database | 4.0 (2024-10-14) | 6,788 合并样品 + 8,618 未合并记录 + 8,580 原始/检出限记录（2,252 BDL）+ 1,833 合并日志 + 388 篇文献 | CC-BY-4.0 | `10.1594/PANGAEA.972999` |
| USGS SMS-MetalML | v1.1 (2026-09) | 1,968 条实测海底块状硫化物矿床样品（65 个匹配热液区）+ 125 条引用 | Public Domain / CC0 | `10.5066/P13PYBJL` |
| GPlates MERDITH2021 Full-Plate Model | 2021 (13 地质时期) | 0–1000 Ma 古海岸线、古洋中脊/俯冲带板块边界 + 20 处蛇纹石化/蛇绿岩/太古宙绿岩带迁移轨迹 | CC-BY-4.0 | `10.1016/j.earscirev.2020.103477` |
| PANGAEA · IODP Expedition 357 | 2016–2017 (11 钻孔) | Lost City 基底亚特兰蒂斯地块 19 条全岩主微量化学 + 19 条地下微生物细胞丰度 | CC-BY-3.0 | `10.14379/iodp.pr.357.2016` |
| OpenAlex 全球学术文献强相关库 | 2026-12 (v5.0 扩充) | 716 篇强相关核心论文（覆盖四大支柱并从真实摘要结构化抽取温压/矿物/生物要点） | CC0 1.0 | `api.openalex.org` |
| 公开专利文献强相关库 | 2026-12 (v5.0 核验) | 42 项核验公开专利（蛇纹石化产氢固碳、地质氢、深海气密采样器、高压生物反应器与 SMS 矿床） | 公共领域政府专利文献 | `patents.google.com` |
| Peter Bird PB2002 Plate Boundaries | 2003 (`fraxen/tectonicplates`) | 1,687 条洋中脊 / 海沟 / 转换断层矢量线 | ODC-By 1.0 | `10.1029/2001GC000252` |
| Natural Earth Land & Bathymetry | 50m / 10m | 陆地海岸线 + 200m / 2000m / 6000m / 8000m 深海等深线 | Public Domain | `naturalearthdata.com` |

## 二、目录结构

- `site/`：可直接部署的纯静态站点（入口 `index.html` + `data/manifest.json` + ≤3 MB 分块 gzip JSON）
- `src/`：模块化前端源码（`styles.css`、`core.js`、`map.js`、`paleo.js`、`star.js`、`charts.js`、`minerals_bio.js`、`dialogs.js`、`views.js`、`offline.js`、`app.js`）
- `scripts/`：可复现的 Python ETL、板块重建、核验与打包脚本（含 `build_paleo_reconstruction.py` 与 `deploy_github_pages.py`）
- `data/`：标准中间 JSON 与 UTF-8 BOM CSV（含 `census_serpentinization.csv`、`match_review.csv`）
- `docs/`：字段字典（`field_dictionary.md`）与部署说明（`DEPLOY.md`）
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
2. 依次运行全量构建、核对与打包脚本：
```powershell
python scripts/build_core.py
python scripts/build_extended_marhys.py
python scripts/build_geo_and_docs.py
python scripts/verify_data.py
python scripts/package_site_data.py
python scripts/assemble_site.py
```
3. 确认 `verify_data.py` 输出 `TOTAL AUDIT ERRORS: 0` 后，重新上传 `site/` 目录即可。
