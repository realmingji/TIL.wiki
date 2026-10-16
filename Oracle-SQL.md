<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span><span>[Oracle SQL]</span> 특정 월 데이터 조회 및 월별 집계</span></h1><h2><span>1. 학습 목표</span></h2><p><span>Oracle SQL에서 날짜 함수를 활용하여 특정 월의 데이터를 조회하고, 월별 수량을 집계하는 방법을 학습한다.</span></p><p><strong><span>핵심 개념</span></strong></p><ul><li><p><code><span>TO_CHAR()</span></code><span> : 날짜를 원하는 문자열 형식으로 변환</span></p></li><li><p><code><span>TO_DATE()</span></code><span> : 문자열을 날짜 타입으로 변환</span></p></li><li><p><code><span>ADD_MONTHS()</span></code><span> : 날짜에 개월 수 더하기</span></p></li><li><p><code><span>SUM()</span></code><span> : 수치 합계 계산</span></p></li><li><p><code><span>GROUP BY</span></code><span> : 동일한 기준으로 데이터 그룹화</span></p></li></ul><h2><span>2. 최종 SQL 쿼리</span></h2><pre><code><span>SELECT
    TO_CHAR(T.CREATED_AT, 'YYYY-MM') AS TARGET_MONTH,
    SUM(T.QUANTITY) AS TOTAL_QTY
FROM SAMPLE_TABLE T
WHERE T.CATEGORY_ID = 'A001'
  AND T.CREATED_AT &gt;= TO_DATE('2026-09', 'YYYY-MM')
  AND T.CREATED_AT &lt; ADD_MONTHS(
      TO_DATE('2026-09', 'YYYY-MM'), 1
  )
GROUP BY TO_CHAR(T.CREATED_AT, 'YYYY-MM');</span></code></pre><h3><span>쿼리 설명</span></h3>

구문 | 역할
-- | --
TO_CHAR(CREATED_AT, 'YYYY-MM') | 날짜를 연-월 문자열로 변환
SUM(QUANTITY) | 수량 합계 계산
CATEGORY_ID = 'A001' | 특정 분류 데이터만 조회
>= TO_DATE(...) | 해당 월의 시작일부터 조회
< ADD_MONTHS(...) | 다음 달 시작일 이전까지만 조회
GROUP BY | 월별 데이터 그룹화

<h3><span>가장 중요한 패턴</span></h3><pre><code><span>-- 특정 월의 데이터 조회
WHERE T.CREATED_AT &gt;= TO_DATE('2026-09', 'YYYY-MM')
  AND T.CREATED_AT &lt; ADD_MONTHS(
      TO_DATE('2026-09', 'YYYY-MM'), 1
  )</span></code></pre><p><strong><span>한 줄 정리</span></strong></p><blockquote><p><span>Oracle에서 월 단위 조회 시 </span><code><span>TO_DATE()</span></code><span>와 </span><code><span>ADD_MONTHS()</span></code><span>로 날짜 범위를 지정하고, </span><code><span>TO_CHAR()</span></code><span>와 </span><code><span>GROUP BY</span></code><span>를 사용해 데이터를 집계한다. 날짜 컬럼에 함수를 직접 적용하지 않는 범위 조건이 일반적인 인덱스 활용에 유리하다.</span></p></blockquote></body></html><!--EndFragment-->
</body>
</html>