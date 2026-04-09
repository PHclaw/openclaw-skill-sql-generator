# openclaw-skill-sql-generator

自然语言转 SQL 查询生成。支持 MySQL / PostgreSQL / SQLite / SQL Server，自动适配数据库特定语法。

## 功能

- 自然语言描述 → 正确 SQL 语句
- 数据库特定语法适配（日期函数、分页、空值处理）
- 聚合查询 / 窗口函数 / 关联查询
- 性能提示（索引建议）
- 游标分页（解决深度 OFFSET 问题）

## 安装

将 `SKILL.md` 复制到 OpenClaw skills 目录即可。

## 支持数据库

- MySQL
- PostgreSQL
- SQLite
- SQL Server
