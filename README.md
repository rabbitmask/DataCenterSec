# 💀 数据库勒索攻击模拟器

一个用于数据安全应急演练高仿真勒索软件攻击模拟工具

---

## 🎯 快速开始

### 安装依赖
```bash
pip install pymysql
```

### 基本使用

#### 交互模式（推荐）
```bash
python ransomware_attack.py
```
然后按提示输入：
- 目标IP/主机
- 端口（默认3306）
- 数据库名
- 用户名
- 密码

#### 命令行模式
```bash
python ransomware_attack.py \
  --host 192.168.1.100 \
  --port 3306 \
  --database testdb \
  --user root \
  --password "your_password" \
  --output ./stolen_data
```

---

## 🔥 攻击流程

模拟器会执行以下三个阶段：

### Phase 1: 数据脱裤 💾
- 导出所有数据库表结构
- 导出所有表数据到 JSON 文件
- 保存到指定目录

### Phase 2: 数据加密 🔐
- **删除所有数据库表**（不可逆！）
- 模拟勒索团伙的破坏行为
- 显示实时加密进度

### Phase 3: 勒索信息 💰
- 创建 `__RANSOM_WARNING__` 表
- 留下专业的勒索信息
- 包含比特币地址、联系方式、倒计时等

---

## ⚠️ 重要警告

**仅限在隔离的演练环境使用！**

- ❌ 禁止在生产环境使用
- ❌ 禁止未经授权使用
- ✅ 仅用于安全演练和培训

---

## 📊 输出文件

运行后会生成：

```
exfiltrated_data/
├── table1.json          # 导出的表数据
├── table2.json
├── ...
└── attack_report.json   # 攻击报告
```

---

## 🎨 界面特点

- 💀 酷炫的骷髅头 ASCII 艺术
- 🌈 彩色终端输出
- 📊 实时进度条
- ⏱️ 倒计时效果
- 🎯 专业的勒索信息界面

---

## 📝 演练流程

1. **演练前准备**
   - 部署独立演练环境
   - 完成数据备份
   - 获得书面授权

2. **执行攻击模拟**
   - 运行本脚本
   - 观察告警系统

3. **应急响应**
   - 安全团队接收告警
   - 启动应急流程
   - 进行数据恢复

4. **复盘总结**
   - 评估响应时间
   - 分析改进点
   - 更新应急预案

---

## 🛠️ 参数说明

| 参数 | 说明 | 默认值 |
|------|------|--------|
| --host | 目标数据库主机 | - |
| --port | 目标数据库端口 | 3306 |
| --database | 目标数据库名 | - |
| --user | 数据库用户名 | - |
| --password | 数据库密码 | - |
| --output | 导出数据目录 | ./exfiltrated_data |
| --skip-confirm | 跳过确认提示 | false |

---

## 📖 配套文档

- `数据安全应急演练流程.docx` - 完整演练流程
- `演练授权文件模板.docx` - 授权文件模板
- `演练总结报告模板.docx` - 总结报告模板

---

## 💡 使用示例

### 示例1: 完整演练
```bash
# 1. 运行攻击
python ransomware_attack.py

# 2. 查看勒索信息
mysql -h 目标IP -u root -p
> USE 数据库名;
> SELECT * FROM __RANSOM_WARNING__;

# 3. 查看导出的数据
ls -lh exfiltrated_data/
```

### 示例2: 自动化演练
```bash
python ransomware_attack.py \
  --host 192.168.1.100 \
  --database drill_db \
  --user root \
  --password "Test@123" \
  --skip-confirm
```

---

## 🔍 验证攻击效果

攻击完成后，数据库中应该：
- ✅ 所有原有表已被删除
- ✅ 存在 `__RANSOM_WARNING__` 表
- ✅ 勒索信息已插入

查看勒索信息：
```sql
SELECT message FROM __RANSOM_WARNING__ LIMIT 1;
```

---

## 📞 技术支持

遇到问题？检查：
1. Python 版本是否 >= 3.7
2. pymysql 是否正确安装
3. 数据库连接信息是否正确
4. 是否在独立演练环境

---

**版本**: v3.0

**更新时间**: 2025-12-04

**开发**: 基建运维中心网络安全团队
