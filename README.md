# 衛星データ解析のための機械学習ハンズオン（樹種判読編）

栃木県における樹種判読をテーマとして、衛星データ解析に活用できる機械学習・深層学習手法を学べる日本語教材です。

## ディレクトリ構成
```text
sat-tree-species-ml-guide/
├── README.md
├── docs/                   # 技術仕様書・解説記事など
│   └── specification.md
├── notebooks/              # 教材
├── data/
│   ├── raw/                # 生データ
│   │   └── tochigi_forest/ # 栃木県「樹種ポリゴン」
│   └── processed/          # Notebookで生成する前処理済みデータ
└── outputs/                # 学習済みモデル・予測結果・可視化図表などの出力先
```

## データ出典・ライセンス

- 教師データ：栃木県森林資源データ（令和3年〜計測・加工して利用）
- 衛星光学データ：Sentinel-2 Level-2A (ESA / Copernicus)
- 地形データ：Copernicus DEM GLO-30 (ESA / Copernicus)
