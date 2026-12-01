# OpenPan

网盘直链解析 + 多线程下载客户端，Flutter / Material 3 Expressive。

- 应用 ID：`org.dtio.openpan.app`
- 网页版：https://simalth-wang.github.io/openpan/
- 构建：GitHub Actions（`.github/workflows/pages.yml`），从源码包解压后执行
  `flutter build web --release --base-href /openpan/`，产物发布到 Pages。

网页版是纯静态部署（CanvasKit 渲染），解析走浏览器；百度网盘的真实解析需要
一个后端（仓库源码里的 `tools/resolve_server.py`）并用
`--dart-define=OPENPAN_RESOLVER=` 指定，否则回退演示数据。
