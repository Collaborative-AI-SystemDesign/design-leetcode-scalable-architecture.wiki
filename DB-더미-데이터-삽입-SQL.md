-- 논리적으로 맞는 더미데이터는 아닙니다.

-- Problem은 5,000개

-- Example은 15,000개

-- Startercode는 5,000개

-- Testcase는 500,000개


show databases;
show tables;

select * from example;
select * from starter_code;
select * from testcases;
delete from testcases;
delete from starter_code ;
delete from example;
delete from problem;


-- Problem
SET SESSION cte_max_recursion_depth = 100000;

INSERT INTO problem (id, title, description, difficulty, category, constraints)
WITH RECURSIVE seq(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM seq WHERE n < 5000
)
SELECT
    n,
    CONCAT('Title ', n),
    CONCAT('Description for problem ', n),
    ELT(FLOOR(1 + (RAND() * 3)), 'EASY', 'MEDIUM', 'HARD'),
    'ARRAY',
    CONCAT('Constraints for problem ', n)
FROM seq;

-- Example Problem당 3개
INSERT INTO example (id, problem_id, input, output)
SELECT 
  (@row := @row + 1) AS id,
  p.id,
  CONCAT('input_', FLOOR(RAND() * 10000)),
  CONCAT('output_', FLOOR(RAND() * 10000))
FROM problem p
JOIN (
  SELECT 1 UNION ALL
  SELECT 2 UNION ALL
  SELECT 3
) nums,
(SELECT @row := (SELECT IFNULL(MAX(id), 0) FROM example)) AS init;

-- Startercode Problem당 1개
INSERT INTO starter_code (id, problem_id, coding_language, code)
SELECT 
  (@row := @row + 1) AS id,
  p.id AS problem_id,
  'JAVA' AS coding_language,
  CONCAT('public class Solution {\n    public int solve() {\n        return ', FLOOR(RAND() * 1000), ';\n    }\n}') AS code
FROM problem p,
     (SELECT @row := (SELECT IFNULL(MAX(id), 0) FROM starter_code)) AS init;
    
 -- Testcode Problem당 100개
SET SESSION cte_max_recursion_depth = 1000000;

-- 직접 INSERT 하려면 이걸 사용
INSERT INTO testcases (id, problem_id, input, expected_output)
WITH RECURSIVE seq(n) AS (
  SELECT 1
  UNION ALL
  SELECT n + 1 FROM seq WHERE n < 500000
)
SELECT
  (@row := @row + 1) AS id,
  CEIL(n / 100) AS problem_id,
  CONCAT('input_', n),
  CONCAT('output_', n)
FROM seq,
     (SELECT @row := 0) AS init;

