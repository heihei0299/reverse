# reverse

逆向工程工作台：集中存放逆向分析类子项目。

## 子项目

| 目录 | 远端仓库 | 说明 |
| --- | --- | --- |
| `deepseek-app-reverse/` | [heihei0299/deepseek-web-replica](https://github.com/heihei0299/deepseek-web-replica) | DeepSeek 网页版复刻：逆向官方 `/api/v0` 协议（PoW、SSE 路径补丁）+ 零依赖 Node 后端 |

子项目以 git submodule 形式关联，克隆时使用：

```bash
git clone --recurse-submodules git@github.com:heihei0299/reverse.git
# 或克隆后
git submodule update --init --recursive
```

## 新增子项目

```bash
git submodule add git@github.com:heihei0299/<REPO>.git <DIR>
```
