# The Legend of Heroes: Trails in the Sky 1st Chapter Save Validator & Fixer  
# 空之轨迹FC 存档校验与修复工具  

## English Introduction  

This project provides a **save file validation and repair tool** for *The Legend of Heroes: Trails in the Sky 1st Chapter*.  
The tool reimplements Falcom’s internal checksum routine (reverse-engineered from the executable) to verify and correct save data integrity.  

### How It Works
- Detects and decompresses save files if they are stored in **Zstandard** format (`user.dat`).  
- Recalculates the game’s **custom CRC checksum** using the same algorithm found in the original game binary.  
- Compares the stored checksum at offset `0x08` with the computed value.  
- If mismatched, automatically **repairs and rewrites** the save file with a valid checksum.  

### Features
- **Validate** save files for corruption  
- **Auto-repair** mismatched checksums  
- Supports both **compressed** and **uncompressed** saves  
- Lightweight Python script (only depends on `zstandard`)  
- Cross-platform: works on Windows, Linux, and macOS  

### Use Cases
- Recover playability when the game refuses to load due to checksum errors  
- Safely perform **manual hex edits** and then restore checksum validity  
- Serve as a **foundation for a save editor**, enabling modifications such as:  
  - Character levels and EXP  
  - Mira and Sepith values  
  - Inventory and equipment  

### Disclaimer
- This tool is a **fan-made, reverse-engineered utility**.  
- It is not affiliated with Nihon Falcom, XSEED, or any official publisher.  
- For research, preservation, and personal use only.  
- Always back up your save files before making modifications.  
- The README was written by GPT.
---

## 中文介绍  

本项目是一个用于 **《英雄传说：空之轨迹1ST》存档验证与修复** 的工具。  
它完整复现了 Falcom 在游戏执行文件中实现的 **自定义校验算法**，可以检测并修正存档中的 CRC 校验值。  

### 工作原理
- 自动检测存档是否使用 **Zstandard 压缩**，必要时解压。  
- 使用逆向还原的 **专用CRC算法** 重新计算存档校验值。  
- 比对偏移量 `0x08` 的存储校验值与计算结果。  
- 若不一致，则自动修复并覆盖保存。  

### 功能
- **验证** 存档是否损坏  
- **自动修复** 校验错误  
- 支持 **压缩** 与 **非压缩** 存档格式  
- 仅依赖 `zstandard` 的轻量级 Python 脚本  
- 跨平台支持：Windows / Linux / macOS  

### 使用场景
- 修复因校验错误而无法读取的存档  
- 在进行 **手动修改/十六进制编辑** 后，恢复存档合法性  
- 作为 **存档编辑器的基础**，可以进一步扩展：  
  - 修改角色等级与经验  
  - 调整米拉、耀晶片数量  
  - 修改物品与装备  

### 免责声明
- 本工具为 **玩家自制的逆向工程项目**。  
- 与 Nihon Falcom、XSEED 或任何官方发行方无关。  
- 仅供研究、保存与个人使用。  
- 在修改存档前，请务必做好备份。  
- 本文档由GPT所写。  
