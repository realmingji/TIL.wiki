# 📌 동적 SQL (Dynamic SQL)

### 📖 개념
- **언제** : 검색 조건/컬럼/테이블명이 상황에 따라 바뀔 때  
- **어디서** : 팝업 조회, 통계 리포트, 날짜별 파티션 테이블  
- **무슨 상황** : 정적 SQL로 관리하기 어렵고 동적으로 쿼리를 생성해야 할 때  

---

### 📝 코드

##### 1) 테이블명 동적 변경
```sql
DECLARE @sql NVARCHAR(MAX);
DECLARE @tableName NVARCHAR(50) = 'PRODUCTS';

SET @sql = 'SELECT ProductID, ProductName, Price 
            FROM ' + QUOTENAME(@tableName) + ' 
            WHERE Price BETWEEN 100 AND 500';

EXEC sp_executesql @sql;
```
##### 2) 동적 ORDER BY
```sql
DECLARE @sql NAVARCHAR(MAX);
DECLARE @orderCol NVARCHAR(30) = 'OrderDate';

SET @sql = N'SELECT TOP 10 *
            FROM ORDERS
            ORDER BY ' + QUOTENAME(@orderCol) + 'ASC';

EXEC sp_executesql @sql;
```
##### 3) 동적 컬럼
```sql
DECLARE @sql NAVARCHAR(MAX);
DECLARE @orderCol NVARCHAR(30) = 'OrderName';

SET @sql = N'SELECT' + QUOTENAME(@col) + 'FROM ORDERS'';

EXEC sp_executesql @sql;
```

##### 4) 동적 피봇
```sql
DECLARE @sql NVARCHAR(MAX);
DECLARE @cols NVARCHAR(MAX);

-- PIVOT 컬럼 동적
SELECT @cols = STRING_AGG(QUOTENAME(Month), ',')
FROM (SELECT DISTINCT DATENAME(MONTH, OrderDate) AS Month FROM ORDERS) t;

SET @sql = '
SELECT CustomerID, ' + @cols + '
FROM (
    SELECT CustomerID, DATENAME(MONTH, OrderDate) AS Month, TotalAmount
    FROM ORDERS
) src
PIVOT (
    SUM(TotalAmount) FOR Month IN (' + @cols + ')
) p;';

EXEC sp_executesql @sql;
```

### 🚀 실행 방법

##### `1) EXEC(@sql)` -- 생성된 SQL 실행

##### `2) EXEC sp_executesql` -- 생성된 SQL 실행

##### `3) PRINT @sql;` -- 생성된 SQL 확인