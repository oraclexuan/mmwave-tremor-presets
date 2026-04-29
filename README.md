# mmwave-tremor-presets

雷达预设包发布仓库 (供 [radar-tremor](https://github.com/oraclexuan/mmwave-tremor-detection-new-version) 客户端在线获取使用)。

## 给医生

不需要看这个仓库。打开 radar-tremor 软件 → 设备 Tab → 点「**检查预设更新**」按钮即可。

## 给工程师

发布新预设包:

```powershell
# 1. 在主仓库构建 zip
uv run python scripts/build_preset_bundle.py
# → dist_bundles/presets-bundle-2026-XX-XX.zip

# 2. 发布到本仓库
gh release create v2026.XX.XX <zip 路径> --repo oraclexuan/mmwave-tremor-presets
```

医生软件下次点「检查预设更新」就能看到。
