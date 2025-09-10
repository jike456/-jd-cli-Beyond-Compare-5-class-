# Beyond Compare Class 文件反编译修复工具

## 问题描述

Beyond Compare 在使用了官方的 Java to source 插件后，在对比 class 文件时，仍然会出现转换错误的情况。即使使用其他替代反编译器（如 procyon-decompiler），部分文件依然会出现转换错误。

## 解决方案

本仓库提供了一个格式配置包，将其反编译工具替换成了 `jad-cli`，从而解决了部分文件反编译错误的问题，在 Beyond Compare 5 内实现更准确、更稳定的 class 文件对比。

## 使用方法 (在软件内导入)

请直接在 Beyond Compare 软件内部导入本配置：

1.  **下载** 本仓库中的 `BCFormats 2.zip` 文件，并解压。
2.  **打开 Beyond Compare 5**。
3.  点击主菜单中的 **`工具(T)`** -> **`导入设置(I)...`**。
 <img width="1907" height="1045" alt="屏幕截图 2025-09-10 095102" src="https://github.com/user-attachments/assets/c8012c5a-c044-4fcb-b349-65a15718c41f" />

4.  在弹出的文件选择对话框中，找到并选中刚才下载并解压的 **`BCFormats 2`** 文件。
5.  根据提示重启 Beyond Compare。

重启后，Beyond Compare 在对比 class 文件时将使用新的配置，即通过 `jad-cli` 进行反编译。

## 环境要求

-   Beyond Compare 5
-   Java 运行时环境 (JRE) - `jad-cli` 运行所必需。

## 注意

此解决方案专门针对即使使用官方插件或其他替代反编译器仍然存在的错误。

---

# Beyond Compare Class File Decompilation Fix

## Problem Description

After using the official Java to source plugin in Beyond Compare, conversion errors may still occur when comparing class files. Even when using alternative decompilers (such as `procyon-decompiler`), some files may still experience conversion errors.

## Solution

This repository provides a format configuration package that replaces the decompilation tool with `jad-cli`, thereby solving the problem of decompilation errors in some files and achieving more accurate and stable class file comparison within Beyond Compare 5.

## Usage (Internal Software Import)

Please import this configuration directly within the Beyond Compare software:

1.  **Download** the `BCFormats 2.zip` file from this repository and extract it.
2.  **Open Beyond Compare 5**.
3.  Click on the main menu and select **`Tools(T)`** -> **`Import Settings(I)...`**.
   <img width="1907" height="1045" alt="屏幕截图 2025-09-10 095102" src="https://github.com/user-attachments/assets/555801bc-6d7e-4b27-b235-0b3beaa22d01" />

  
4.  In the file selection dialog that appears, locate and select the downloaded and extracted **`BCFormats 2`** file.
5.  Restart Beyond Compare as prompted.

After restarting, Beyond Compare will use the new configuration when comparing class files, which means decompilation will be performed through `jad-cli`.

## Requirements

-   Beyond Compare 5
-   Java Runtime Environment (JRE) - Required for `jad-cli` to run.

## Note

This solution specifically addresses errors that persist even when using official plugins or other alternative decompilers.
