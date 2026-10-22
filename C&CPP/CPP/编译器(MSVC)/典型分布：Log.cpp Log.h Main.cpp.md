## 源码
### Log.cpp
```CPP
#include <iostream>
void Log(const char* message)
{
	std::cout << message << std::endl;
}
```
### Log.h
```CPP
#pragma once
void Log(const char* message);
```
### Main.cpp
```CPP
#include <iostream>
#include "Log.h"
int main()
{
	Log("Hello!");
}
```
## 编译链接流程分析
### 步骤1：预处理
主要就是展开include的内容。
### 步骤2：将翻译单元编译为目标文件
>注意，.h文件并不会被编译。

- `main.obj`：编译器看到 `log("hello")` 的调用，但只有声明没有定义。它不报错，而是生成一个**未解析的外部符号** `log`，留个“占位符”等链接器来填。
- `log.o`：编译器看到 `log` 的完整定义，生成 `log` 这个符号的**定义**。
### 步骤3：链接
接器把 `main.o` 和 `log.o` 拼起来：
- 在 `main.o` 里发现“我需要 `log` 这个符号”
- 在 `log.o` 里找到“我提供了 `log` 这个符号的定义”
- 占位符填成 `log.o` 里函数的实际地址即可