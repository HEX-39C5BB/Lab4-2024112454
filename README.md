# Lab4-2024112454

开源软件开发实践 Lab4：GitHub Actions CI 与自动合并实践。

## 项目内容

- `src/main/java/Solution20.java`：Lab2 修复后的第 20 题最小高度树实现
- `src/test/java/L2024112454_20_Test.java`：9 个 JUnit 5 单元测试
- `.github/workflows/tests.yml`：push / pull request 时运行 `mvn test`
- `.github/workflows/auto-merge.yml`：当 PR 的 `tests` 工作流成功后自动 squash merge

## 本地运行

```bash
mvn test
```

## 自动合并

`auto-merge` 工作流由 `tests` 工作流完成后触发；当 `tests` 由 pull request 触发且成功时，使用 `gh pr merge --squash` 合并对应的 open PR。

## 自动合并验证

本分支用于验证 PR 在 `tests` 工作流成功后由 `auto-merge` 工作流自动 squash merge。
