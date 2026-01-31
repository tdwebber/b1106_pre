Gemini 3 Pro

我已根据您的要求，基于 Main.java 重新实现了游戏规则，并保存为 MainV4.java。
修改内容：
胜利条件：连成 4 个（WIN_LENGTH = 4）。
失败条件：连成 3 个（LOSE_LENGTH = 3）。
判定逻辑：
如果某一步棋同时触发了胜利（>=4）和失败（==3），判定为胜利（例如：填补空位同时形成了3连和4连）。
如果只触发了3连（且没有达到4连），判定为失败。
新建文件：代码保存在 MainV4.java 中，未覆盖原文件。
如何运行：
javac MainV4.javajava MainV4