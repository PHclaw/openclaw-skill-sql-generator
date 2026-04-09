# openclaw-skill-sql-generator

## 简介

自然语言转 SQL 查询生成 Skill。根据业务问题描述，生成正确的 SQL 语句，支持 MySQL / PostgreSQL / SQLite / SQL Server。

## 触发场景

- "怎么写 SQL"、"how to query"
- "自然语言转 SQL"、"text to SQL"
- "帮我写个查询"、"write a query"
- "这个 SQL 怎么写"
- 描述数据需求（如"查过去30天每天的订单量"）

## 核心流程

### 第一步：信息收集

生成 SQL 前必须确认：

1. **数据库类型**：MySQL / PostgreSQL / SQLite / SQL Server？
2. **表结构**：列名、数据类型、关联关系
3. **业务逻辑**：查询的目的是什么？
4. **输出格式**：结果怎么用？

如果用户没提供表结构，要求补充。

### 第二步：生成 SQL

**示例 1：聚合统计**
```
自然语言：查过去7天每天的新增用户数
表：users(id, created_at, name)
```
```sql
SELECT DATE(created_at) AS date, COUNT(*) AS new_users
FROM users
WHERE created_at >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY DATE(created_at)
ORDER BY date;
```

**示例 2：关联查询**
```
自然语言：查每个用户的订单数量和总金额
表：users(id, name), orders(id, user_id, amount, created_at)
```
```sql
SELECT
    u.id,
    u.name,
    COUNT(o.id) AS order_count,
    COALESCE(SUM(o.amount), 0) AS total_amount
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name
ORDER BY total_amount DESC;
```

**示例 3：窗口函数**
```
自然语言：查每个部门的工资排名前3的员工
表：employees(id, name, dept, salary)
```
```sql
SELECT *
FROM (
    SELECT
        name,
        dept,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY dept
            ORDER BY salary DESC
        ) AS rank_in_dept
    FROM employees
) ranked
WHERE rank_in_dept <= 3;
```

**示例 4：分页查询**
```
自然语言：查第3页（每页20条）的订单
表：orders(id, user_id, amount, created_at)
```
```sql
-- MySQL / PostgreSQL
SELECT *
FROM orders
ORDER BY id DESC
LIMIT 20 OFFSET 40;  -- OFFSET = (page-1) * page_size

-- SQL Server
SELECT *
FROM orders
ORDER BY id DESC
OFFSET 40 ROWS FETCH NEXT 20 ROWS ONLY;
```

### 第三步：数据库特定语法

**MySQL：**
```sql
-- 日期加减
WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)

-- 分页
LIMIT 20 OFFSET 40

-- 字符串拼接
CONCAT(first_name, ' ', last_name)

-- 空值处理
IFNULL(amount, 0)
```

**PostgreSQL：**
```sql
-- 日期加减
WHERE created_at >= CURRENT_DATE - INTERVAL '7 days'

-- 分页
LIMIT 20 OFFSET 40

-- 字符串拼接
first_name || ' ' || last_name

-- 空值处理
COALESCE(amount, 0)
```

**SQLite：**
```sql
-- 日期（SQLite 无原生 INTERVAL，用 strftime）
WHERE created_at >= date('now', '-7 days')

-- 分页
LIMIT 20 OFFSET 40

-- 空值处理
IFNULL(amount, 0)
```

### 第四步：输出格式

```
## SQL 生成

### 需求
<自然语言描述>

### 数据库
MySQL / PostgreSQL / SQLite

### SQL
```sql
<生成的 SQL>
```

### 说明
- 使用了什么技巧（如窗口函数、子查询）
- 性能提示（如有必要加索引）
- 结果示例
```

## 注意事项

- 生成前确认数据库类型，语法有差异
- 大表查询注意加 WHERE 条件，避免全表扫描
- 聚合查询注意 GROUP BY 完整性
- 涉及金额计算用 DECIMAL，不要用 FLOAT