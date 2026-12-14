> [!NOTE]
> **Archived (2019 – 2026)**
>
> 这个项目始于 2019 年 9 月，一路走过七年，止步于 `v0.7.61`。它曾是我用来顺手解决终端日常琐事的瑞士军刀；但如今现代 CLI 生态和 AI Agent 已经能更好地接管这些工作流，许多当年接入的第三方接口也已随时间失效。项目即日起停止维护并归档，代码保留供参考。感谢每一位曾给过 Star 或用过它的朋友。
>
> Started in September 2019, this project ran for seven years and concludes at `v0.7.61`. It served as my everyday terminal Swiss-army knife, but modern CLI tools and AI agents now handle most of these workflows far better, and many integrated third-party APIs have since retired. This repository is now archived and read-only. Thanks to everyone who starred or used it along the way.

# QuickStart_Rhy

```shell
pip3 install quickstart-rhy                                         # stable version
pip3 install git+https://github.com/Rhythmicc/quickstart-rhy.git -U # beta version but more features
```

| Key  | Value                                              |
| :--: | -------------------------------------------------- |
| ENV  | **^Python 3.7**                                    |
| FONT | **Cascadia Code / Meslo**                          |

## Tab Complete

1. fig

   ```shell
   npx @fig/publish-spec -p complete/fig/qs-<your language>.ts --name qs
   ```

2. zsh

   ```shell
   mv _qs /path/in/$FPATH/
   ```
