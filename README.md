# Jumpchk

业余搞 A 股量化，也做 MT5。

## 一路怎么走过来的

最早是桌面的 quant_system。Python 写的窗口程序，行情、指标、回测都塞在里面。能用，但改不动：界面和逻辑缠在一起，加个小功能要翻半天。

后来推倒重写成 Web 版，也就是现在的 quant_web。后端 FastAPI，前端 React，行情存 SQLite 只读库。现在有 16 个板块，看盘、数据浏览、情绪周期、因子挖掘、回测、模拟交易都在里面。

中间还试过两版，quant_miniqmt_web 和 quant_miniqmt，想把 MiniQMT 的分钟线和逐笔接进来。数据源比框架难缠得多，两版都没走完。

现在 quant_web 开源了。MT5 那边还在自己用，暂时没开源。

## quant_web 大概是什么

一个本机自己用的 A 股工作台。832 个文件，Python 14 万行，TypeScript 6 万多行。

分三层。最下面是数据源适配，换行情源不用动业务代码；中间是 16 个业务板块；最上面是运行治理，管行情健康、任务白名单、交易时段这些。

有个规矩一直留着：每个回测结果都得记 `data_as_of` 和 `rebalance_date`，证明信号是收盘后拿到的、执行在下一个交易日。缺这两项的结果只能当反证放着，不能拿去下结论。

在线预览：https://jumpchk.github.io/quant_web/
仓库：https://github.com/Jumpchk/quant_web

## 说明

代码基本是看文档、翻别人的项目、反复试错写出来的，谈不上多专业。踩过的坑和记下的规矩，大概比代码本身有用一点。

850163241@qq.com
