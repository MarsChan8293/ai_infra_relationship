# 提交前图谱检查

每个本地克隆在仓库根目录执行一次（如已有自定义 hooksPath，请将检查串入原 hook）：

```sh
python3 -m pip install -r scripts/requirements.txt
git config --local core.hooksPath .githooks
```

提交时自动在临时目录校验 Git 暂存快照中的双链、节点 Schema、重新生成的软件索引总数和逐项路径。失败会阻止提交，未暂存修改不会影响结果。网页及 API 提交不运行本地 hook，仍由 Actions 校验。

检查已提交的索引是否与当前源文件一致：

```sh
python3 scripts/generate-software-project-index.py --check
```

若有差异，运行同一命令去掉 --check 重新生成。两个工作流的生成步骤也会核对项目总数、缺项及重复路径。新增项目后允许同步工作流自动回写索引。
