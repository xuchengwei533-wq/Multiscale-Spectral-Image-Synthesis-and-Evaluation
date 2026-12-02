# 红外与可见光融合数据集

本目录保存 LLVIP、FMB、MSRS 和 MFNet 的图像、原始标注及数据划分。下表按配对原图计数。文件名、字节数及 SHA-256 在 [manifest.json](manifest.json) 中，机器可读的校验清单为 [SHA256SUMS](SHA256SUMS)。

| 数据集 | 训练 | 验证 | 测试 | 文件 |
|---|---:|---:|---:|---|
| LLVIP | 12,025 | — | 3,463 | `LLVIP/LLVIP.zip.part01` 至 `part03`，还原为 `LLVIP/LLVIP.zip` |
| FMB | 1,220 | — | 280 | `FMB/train.zip`、`FMB/test.zip` |
| MSRS | 1,083 | — | 361 | `MSRS/MSRS.zip` |
| MFNet | 784 | 392 | 393 | `MFNet/MFNet-dataset-v1.zip` |

## 校验和还原 LLVIP

在安装 Git LFS 的环境中克隆仓库，执行 `git lfs pull` 取得七个二进制文件后，进入仓库的 `dataset/` 目录执行下列命令。还原后的原始 ZIP 占用约 4 GB。

**Linux**

```bash
sha256sum -c SHA256SUMS &&
  cat LLVIP/LLVIP.zip.part01 LLVIP/LLVIP.zip.part02 LLVIP/LLVIP.zip.part03 > LLVIP/LLVIP.zip &&
  echo 'b3b55475c093ac54663c467859eb31a82b840b53a7196ad1887cb547e4518b45  LLVIP/LLVIP.zip' | sha256sum -c -
```

**Windows PowerShell**

```powershell
$manifest = Get-Content -Raw manifest.json | ConvertFrom-Json
foreach ($asset in $manifest.assets) {
  if ((Get-FileHash -Algorithm SHA256 -LiteralPath $asset.filename).Hash -ne $asset.sha256) {
    throw ('SHA-256 mismatch: ' + $asset.filename)
  }
}
$out = [IO.File]::Open((Join-Path (Get-Location) $manifest.reconstructed.filename), [IO.FileMode]::CreateNew)
try {
  foreach ($part in $manifest.reconstructed.parts_in_order) {
    $inputFile = [IO.File]::OpenRead((Join-Path (Get-Location) $part))
    try { $inputFile.CopyTo($out) } finally { $inputFile.Dispose() }
  }
} finally { $out.Dispose() }
if ((Get-FileHash -Algorithm SHA256 -LiteralPath $manifest.reconstructed.filename).Hash -ne $manifest.reconstructed.sha256) {
  throw 'Reconstructed LLVIP.zip failed SHA-256 verification.'
}
```

还原后即可用支持 ZIP 的工具展开四套数据。FMB 两个压缩文件保留发布包内的 `train/` 和 `test/` 路径。MSRS 重新封装自作者仓库提交 `5fa66e33c5ba875eec4de4f5a5bf609bdcc566c5` 的原始 `{train,test}/{vi,ir,Segmentation_labels}` 目录，全部 PNG 保持原始文件内容。

## 划分与文件说明

- [splits/](splits/) 下各文件每行一个图像编号。LLVIP、FMB、MSRS 的训练和测试清单来自原始压缩包或作者目录。
- LLVIP 收录 15,488 组行人检测标注，以同一编号关联可见光、红外和 XML。
- FMB 的 `Visible`、`Infrared`、`Label` 和 `color` 文件夹保留原始图像、语义标签和标签可视化。
- MFNet 原包的四通道 PNG 以 RGB 三通道存储可见光，第四通道存储热红外。`images/` 中共有 1,606 张，1,569 个有标签的原图编号进入官方拆分。`MFNet_train_as_released.txt` 保留作者训练表的 784 个原始编号和 784 个水平翻转编号。`MFNet_train.txt` 仅列原图。
- [MFNet_test_without_MSRS_train.txt](splits/MFNet_test_without_MSRS_train.txt) 保存从官方 393 个测试样本中剔除与 MSRS 训练图逐像素重合的 277 个样本后保留的 116 个编号。[LLVIP_test_timing48.txt](splits/LLVIP_test_timing48.txt) 保存从完整测试集选取的 48 个固定测速编号。这两张清单记录项目使用的子集。

## 来源与引用

各数据集使用作者发布的使用条款。使用图像、标注或数据集时请引用原作者。四篇引用已整理为 [BibTeX](references.bib)。

- **LLVIP**，Jia 等，ICCV Workshops 2021。[作者项目](https://bupt-ai-cz.github.io/LLVIP/) · [论文](https://doi.org/10.1109/ICCVW54120.2021.00389)
- **FMB**，Liu 等，ICCV 2023。[作者项目](https://github.com/JinyuanLiu-CV/SegMiF) · [论文](https://doi.org/10.1109/ICCV51070.2023.00745)
- **MSRS**，Tang 等，Information Fusion 2022。[原始数据版本](https://github.com/Linfeng-Tang/MSRS/tree/5fa66e33c5ba875eec4de4f5a5bf609bdcc566c5) · [论文](https://doi.org/10.1016/j.inffus.2022.03.007)
- **MFNet**，Ha 等，IROS 2017。[作者项目](https://www.mi.t.u-tokyo.ac.jp/projects/mil_multispectral/index.html) · [本快照的完整原包镜像](https://www.kaggle.com/datasets/danialqashqai/mfnet-dataset/versions/1) · [论文](https://doi.org/10.1109/IROS.2017.8206396)
