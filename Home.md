# druid-multi-tenant-starter
## 测试用例
> 目前已覆盖50多种SQL测试用例

### 测试用例1
```
原SQL   -------------------------------------------------------------------------- 
SELECT id, name,tenant_id FROM role
预期SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1540616714700591104
```
### 测试用例2
```
原SQL   -------------------------------------------------------------------------- 
select * from user s where s.name='333'
预期SQL -------------------------------------------------------------------------- 
SELECT *
FROM user s
WHERE s.name = '333'
	AND s.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT *
FROM user s
WHERE s.name = '333'
	AND s.tenant_id = 1540616714700591104
```
### 测试用例3
```
原SQL   -------------------------------------------------------------------------- 
select tenant_id from people where id in (select id from user s)
预期SQL -------------------------------------------------------------------------- 
SELECT tenant_id
FROM people
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT tenant_id
FROM people
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND tenant_id = 1540616714700591104
```
### 测试用例4
```
原SQL   -------------------------------------------------------------------------- 
select tenant_id from people where id in (select id from user s) and id in (select u.id from user u)
预期SQL -------------------------------------------------------------------------- 
SELECT tenant_id
FROM people
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND id IN (
		SELECT u.id
		FROM user u
		WHERE u.tenant_id = 1540616714700591104
	)
	AND tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT tenant_id
FROM people
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND id IN (
		SELECT u.id
		FROM user u
		WHERE u.tenant_id = 1540616714700591104
	)
	AND tenant_id = 1540616714700591104
```
### 测试用例5
```
原SQL   -------------------------------------------------------------------------- 
select tenant_id from people where id in (select id from user s) and id in (select u.id from user u) and tenant_id in (select u.tenant_id from user u)
预期SQL -------------------------------------------------------------------------- 
SELECT tenant_id
FROM people
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND id IN (
		SELECT u.id
		FROM user u
		WHERE u.tenant_id = 1540616714700591104
	)
	AND tenant_id IN (
		SELECT u.tenant_id
		FROM user u
		WHERE u.tenant_id = 1540616714700591104
	)
结果SQL -------------------------------------------------------------------------- 
SELECT tenant_id
FROM people
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND id IN (
		SELECT u.id
		FROM user u
		WHERE u.tenant_id = 1540616714700591104
	)
	AND tenant_id IN (
		SELECT u.tenant_id
		FROM user u
		WHERE u.tenant_id = 1540616714700591104
	)
```
### 测试用例6
```
原SQL   -------------------------------------------------------------------------- 
select p.tenant_id, (select u.name from user u where u.id=p.user_id) from people p
预期SQL -------------------------------------------------------------------------- 
SELECT p.tenant_id
	, (
		SELECT u.name
		FROM user u
		WHERE u.id = p.user_id
			AND u.tenant_id = 1540616714700591104
	)
FROM people p
WHERE p.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT p.tenant_id
	, (
		SELECT u.name
		FROM user u
		WHERE u.id = p.user_id
			AND u.tenant_id = 1540616714700591104
	)
FROM people p
WHERE p.tenant_id = 1540616714700591104
```
### 测试用例7
```
原SQL   -------------------------------------------------------------------------- 
select p.tenant_id, (select u.name from user u where u.id=p.user_id), (select s.name from user s where s.id=p.user_id) from people p
预期SQL -------------------------------------------------------------------------- 
SELECT p.tenant_id
	, (
		SELECT u.name
		FROM user u
		WHERE u.id = p.user_id
			AND u.tenant_id = 1540616714700591104
	)
	, (
		SELECT s.name
		FROM user s
		WHERE s.id = p.user_id
			AND s.tenant_id = 1540616714700591104
	)
FROM people p
WHERE p.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT p.tenant_id
	, (
		SELECT u.name
		FROM user u
		WHERE u.id = p.user_id
			AND u.tenant_id = 1540616714700591104
	)
	, (
		SELECT s.name
		FROM user s
		WHERE s.id = p.user_id
			AND s.tenant_id = 1540616714700591104
	)
FROM people p
WHERE p.tenant_id = 1540616714700591104
```
### 测试用例8
```
原SQL   -------------------------------------------------------------------------- 
select p.tenant_id, (select u.name, (select s.name from user s where s.id=p.user_id) from user u where u.id=p.user_id) from people p
预期SQL -------------------------------------------------------------------------- 
SELECT p.tenant_id
	, (
		SELECT u.name
			, (
				SELECT s.name
				FROM user s
				WHERE s.id = p.user_id
					AND s.tenant_id = 1540616714700591104
			)
		FROM user u
		WHERE u.id = p.user_id
			AND u.tenant_id = 1540616714700591104
	)
FROM people p
WHERE p.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT p.tenant_id
	, (
		SELECT u.name
			, (
				SELECT s.name
				FROM user s
				WHERE s.id = p.user_id
					AND s.tenant_id = 1540616714700591104
			)
		FROM user u
		WHERE u.id = p.user_id
			AND u.tenant_id = 1540616714700591104
	)
FROM people p
WHERE p.tenant_id = 1540616714700591104
```
### 测试用例9
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.* FROM `user` u JOIN user_role ur ON ur.user_id = u.id
预期SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例10
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.* FROM `user` u JOIN user_role ur ON ur.user_id = u.id AND u.id = 22
预期SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id = 22
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id = 22
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例11
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.*, (select ur.name from role r where r.id=ur.role_id) as r_name FROM `user` u JOIN user_role ur ON ur.user_id = u.id AND u.id = 22
预期SQL -------------------------------------------------------------------------- 
SELECT u.*
	, (
		SELECT ur.name
		FROM role r
		WHERE r.id = ur.role_id
			AND r.tenant_id = 1540616714700591104
	) AS r_name
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id = 22
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*
	, (
		SELECT ur.name
		FROM role r
		WHERE r.id = ur.role_id
			AND r.tenant_id = 1540616714700591104
	) AS r_name
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id = 22
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例12
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.* FROM `user` u JOIN user_role ur ON ur.user_id = u.id AND ur.role_id in (select r.id from role r)
预期SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.role_id IN (
			SELECT r.id
			FROM role r
			WHERE r.tenant_id = 1540616714700591104
		)
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.role_id IN (
			SELECT r.id
			FROM role r
			WHERE r.tenant_id = 1540616714700591104
		)
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例13
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.* FROM `user` u JOIN user_role ur ON ur.user_id = u.id AND ur.role_id in (select r.id from role r) AND ur.test_id in (select r.test_id from role r)
预期SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.role_id IN (
			SELECT r.id
			FROM role r
			WHERE r.tenant_id = 1540616714700591104
		)
		AND ur.test_id IN (
			SELECT r.test_id
			FROM role r
			WHERE r.tenant_id = 1540616714700591104
		)
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.role_id IN (
			SELECT r.id
			FROM role r
			WHERE r.tenant_id = 1540616714700591104
		)
		AND ur.test_id IN (
			SELECT r.test_id
			FROM role r
			WHERE r.tenant_id = 1540616714700591104
		)
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例14
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.* FROM `user` u LEFT JOIN user_role ur ON ur.user_id = u.id
预期SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	LEFT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	LEFT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例15
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.* FROM `user` u RIGHT JOIN user_role ur ON ur.user_id = u.id
预期SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	RIGHT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*
FROM `user` u
	RIGHT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例16
```
原SQL   -------------------------------------------------------------------------- 
SELECT COUNT( * ), id FROM `user` GROUP BY id HAVING COUNT( * ) >= 1
预期SQL -------------------------------------------------------------------------- 
SELECT COUNT(*), id
FROM `user`
WHERE tenant_id = 1540616714700591104
GROUP BY id
HAVING COUNT(*) >= 1
结果SQL -------------------------------------------------------------------------- 
SELECT COUNT(*), id
FROM `user`
WHERE tenant_id = 1540616714700591104
GROUP BY id
HAVING COUNT(*) >= 1
```
### 测试用例17
```
原SQL   -------------------------------------------------------------------------- 
SELECT EXISTS ( SELECT * FROM `user` WHERE username = ?) d
预期SQL -------------------------------------------------------------------------- 
SELECT EXISTS (
		SELECT *
		FROM `user`
		WHERE username = ?
			AND tenant_id = 1540616714700591104
	) AS d
结果SQL -------------------------------------------------------------------------- 
SELECT EXISTS (
		SELECT *
		FROM `user`
		WHERE username = ?
			AND tenant_id = 1540616714700591104
	) AS d
```
### 测试用例18
```
原SQL   -------------------------------------------------------------------------- 
SELECT EXISTS ( select tenant_id from people where id in (select id from user s)) d
预期SQL -------------------------------------------------------------------------- 
SELECT EXISTS (
		SELECT tenant_id
		FROM people
		WHERE id IN (
				SELECT id
				FROM user s
				WHERE s.tenant_id = 1540616714700591104
			)
			AND tenant_id = 1540616714700591104
	) AS d
结果SQL -------------------------------------------------------------------------- 
SELECT EXISTS (
		SELECT tenant_id
		FROM people
		WHERE id IN (
				SELECT id
				FROM user s
				WHERE s.tenant_id = 1540616714700591104
			)
			AND tenant_id = 1540616714700591104
	) AS d
```
### 测试用例19
```
原SQL   -------------------------------------------------------------------------- 
SELECT username FROM `user`  union SELECT username FROM account
预期SQL -------------------------------------------------------------------------- 
SELECT username
FROM `user`
WHERE tenant_id = 1540616714700591104
UNION
SELECT username
FROM account
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT username
FROM `user`
WHERE tenant_id = 1540616714700591104
UNION
SELECT username
FROM account
WHERE tenant_id = 1540616714700591104
```
### 测试用例20
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.*,r.id AS r_id,r.NAME AS r_name FROM `user` u LEFT JOIN user_role ur ON ur.user_id=u.id LEFT JOIN role r ON r.id=ur.role_id AND u.id=22
预期SQL -------------------------------------------------------------------------- 
SELECT u.*, r.id AS r_id, r.NAME AS r_name
FROM `user` u
	LEFT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
	LEFT JOIN role r
	ON r.id = ur.role_id
		AND u.id = 22
		AND r.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*, r.id AS r_id, r.NAME AS r_name
FROM `user` u
	LEFT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
	LEFT JOIN role r
	ON r.id = ur.role_id
		AND u.id = 22
		AND r.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例21
```
原SQL   -------------------------------------------------------------------------- 
SELECT u.*,r.id AS r_id,r.NAME AS r_name FROM `user` u LEFT JOIN user_role ur ON ur.user_id=u.id LEFT JOIN role r ON r.id=ur.role_id AND u.id=22 LEFT JOIN menu m on m.role_id = r.id
预期SQL -------------------------------------------------------------------------- 
SELECT u.*, r.id AS r_id, r.NAME AS r_name
FROM `user` u
	LEFT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
	LEFT JOIN role r
	ON r.id = ur.role_id
		AND u.id = 22
		AND r.tenant_id = 1540616714700591104
	LEFT JOIN menu m
	ON m.role_id = r.id
		AND m.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*, r.id AS r_id, r.NAME AS r_name
FROM `user` u
	LEFT JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
	LEFT JOIN role r
	ON r.id = ur.role_id
		AND u.id = 22
		AND r.tenant_id = 1540616714700591104
	LEFT JOIN menu m
	ON m.role_id = r.id
		AND m.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例22
```
原SQL   -------------------------------------------------------------------------- 
select a,b from (select * from table_a) temp where temp.a = 'a';
预期SQL -------------------------------------------------------------------------- 
SELECT a, b
FROM (
	SELECT *
	FROM table_a
	WHERE tenant_id = 1540616714700591104
) temp
WHERE temp.a = 'a';
结果SQL -------------------------------------------------------------------------- 
SELECT a, b
FROM (
	SELECT *
	FROM table_a
	WHERE tenant_id = 1540616714700591104
) temp
WHERE temp.a = 'a';
```
### 测试用例23
```
原SQL   -------------------------------------------------------------------------- 
SELECT temp.* FROM (SELECT * FROM `user`) temp JOIN user_role ur ON ur.user_id=temp.id WHERE temp.a='a';
预期SQL -------------------------------------------------------------------------- 
SELECT temp.*
FROM (
	SELECT *
	FROM `user`
	WHERE tenant_id = 1540616714700591104
) temp
	JOIN user_role ur
	ON ur.user_id = temp.id
		AND ur.tenant_id = 1540616714700591104
WHERE temp.a = 'a';
结果SQL -------------------------------------------------------------------------- 
SELECT temp.*
FROM (
	SELECT *
	FROM `user`
	WHERE tenant_id = 1540616714700591104
) temp
	JOIN user_role ur
	ON ur.user_id = temp.id
		AND ur.tenant_id = 1540616714700591104
WHERE temp.a = 'a';
```
### 测试用例24
```
原SQL   -------------------------------------------------------------------------- 
SELECT id, name,tenant_id FROM role where tenant_id=1
预期SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1
结果SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1
```
### 测试用例25
```
原SQL   -------------------------------------------------------------------------- 
delete from user u where u.id = 1
预期SQL -------------------------------------------------------------------------- 
DELETE FROM user u
WHERE u.id = 1
	AND u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
DELETE FROM user u
WHERE u.id = 1
	AND u.tenant_id = 1540616714700591104
```
### 测试用例26
```
原SQL   -------------------------------------------------------------------------- 
delete from user where id in ( select id from user s )
预期SQL -------------------------------------------------------------------------- 
DELETE FROM user
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
DELETE FROM user
WHERE id IN (
		SELECT id
		FROM user s
		WHERE s.tenant_id = 1540616714700591104
	)
	AND tenant_id = 1540616714700591104
```
### 测试用例27
```
原SQL   -------------------------------------------------------------------------- 
DELETE FROM system_permission_data sp LEFT JOIN system_role_data_relation re ON sp.id=re.data_id LEFT JOIN system_role sr ON sr.id=re.role_id WHERE sr.id=1
预期SQL -------------------------------------------------------------------------- 
DELETE FROM system_permission_data sp
	LEFT JOIN system_role_data_relation re
	ON sp.id = re.data_id
		AND re.tenant_id = 1540616714700591104
	LEFT JOIN system_role sr
	ON sr.id = re.role_id
		AND sr.tenant_id = 1540616714700591104
WHERE sr.id = 1
	AND sp.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
DELETE FROM system_permission_data sp
	LEFT JOIN system_role_data_relation re
	ON sp.id = re.data_id
		AND re.tenant_id = 1540616714700591104
	LEFT JOIN system_role sr
	ON sr.id = re.role_id
		AND sr.tenant_id = 1540616714700591104
WHERE sr.id = 1
	AND sp.tenant_id = 1540616714700591104
```
### 测试用例28
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO `user` (`id`,`username`,`password`) VALUES (?,?,?)
预期SQL -------------------------------------------------------------------------- 
INSERT INTO `user` (`id`, `username`, `password`, tenant_id)
VALUES (?, ?, ?, 1540616714700591104)
结果SQL -------------------------------------------------------------------------- 
INSERT INTO `user` (`id`, `username`, `password`, tenant_id)
VALUES (?, ?, ?, 1540616714700591104)
```
### 测试用例29
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO `user` (`id`,`username`,`password`) VALUES (?,?,?) , (?,?,?) , (?,?,?)
预期SQL -------------------------------------------------------------------------- 
INSERT INTO `user` (`id`, `username`, `password`, tenant_id)
VALUES (?, ?, ?, 1540616714700591104),
	(?, ?, ?, 1540616714700591104),
	(?, ?, ?, 1540616714700591104)
结果SQL -------------------------------------------------------------------------- 
INSERT INTO `user` (`id`, `username`, `password`, tenant_id)
VALUES (?, ?, ?, 1540616714700591104),
	(?, ?, ?, 1540616714700591104),
	(?, ?, ?, 1540616714700591104)
```
### 测试用例30
```
原SQL   -------------------------------------------------------------------------- 
update user u set ds=?, u.name=?,id='fdf' ,ddd=? where id =?
预期SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id = ?
	AND u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id = ?
	AND u.tenant_id = 1540616714700591104
```
### 测试用例31
```
原SQL   -------------------------------------------------------------------------- 
update user u set ds=?, u.name=?,id='fdf' ,ddd=? where id in(1,2,3)
预期SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id IN (1, 2, 3)
	AND u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id IN (1, 2, 3)
	AND u.tenant_id = 1540616714700591104
```
### 测试用例32
```
原SQL   -------------------------------------------------------------------------- 
update user u set ds=?, u.name=?,id='fdf' ,ddd=? where id in(SELECT ur.user_id from user_role ur)
预期SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id IN (
		SELECT ur.user_id
		FROM user_role ur
		WHERE ur.tenant_id = 1540616714700591104
	)
	AND u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id IN (
		SELECT ur.user_id
		FROM user_role ur
		WHERE ur.tenant_id = 1540616714700591104
	)
	AND u.tenant_id = 1540616714700591104
```
### 测试用例33
```
原SQL   -------------------------------------------------------------------------- 
update user u set ds=?, u.name=?,id='fdf' ,ddd=? where id in(SELECT ur.user_id from user_role ur where ur.id=1)
预期SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id IN (
		SELECT ur.user_id
		FROM user_role ur
		WHERE ur.id = 1
			AND ur.tenant_id = 1540616714700591104
	)
	AND u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
UPDATE user u
SET ds = ?, u.name = ?, id = 'fdf', ddd = ?
WHERE id IN (
		SELECT ur.user_id
		FROM user_role ur
		WHERE ur.id = 1
			AND ur.tenant_id = 1540616714700591104
	)
	AND u.tenant_id = 1540616714700591104
```
### 测试用例34
```
原SQL   -------------------------------------------------------------------------- 
UPDATE `user` u JOIN user_role ur ON ur.user_id = u.id AND u.id = 111 SET u.qr_code='1212'
预期SQL -------------------------------------------------------------------------- 
UPDATE `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id = 111
		AND ur.tenant_id = 1540616714700591104
SET u.qr_code = '1212'
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
UPDATE `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id = 111
		AND ur.tenant_id = 1540616714700591104
SET u.qr_code = '1212'
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例35
```
原SQL   -------------------------------------------------------------------------- 
UPDATE `user` u JOIN user_role ur ON ur.user_id = u.id AND u.id in(SELECT urr.user_id from user_role urr) SET u.qr_code='1212'
预期SQL -------------------------------------------------------------------------- 
UPDATE `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id IN (
			SELECT urr.user_id
			FROM user_role urr
			WHERE urr.tenant_id = 1540616714700591104
		)
		AND ur.tenant_id = 1540616714700591104
SET u.qr_code = '1212'
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
UPDATE `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND u.id IN (
			SELECT urr.user_id
			FROM user_role urr
			WHERE urr.tenant_id = 1540616714700591104
		)
		AND ur.tenant_id = 1540616714700591104
SET u.qr_code = '1212'
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例36
```
原SQL   -------------------------------------------------------------------------- 
update user    set name =    case         when id = 1 then 'name1'         when id = 2 then 'name2'         when id = 3 then 'name3'     end     where id in (11,22,33,3);
预期SQL -------------------------------------------------------------------------- 
UPDATE user
SET name = CASE 
	WHEN id = 1 THEN 'name1'
	WHEN id = 2 THEN 'name2'
	WHEN id = 3 THEN 'name3'
END
WHERE id IN (11, 22, 33, 3)
	AND tenant_id = 1540616714700591104;
结果SQL -------------------------------------------------------------------------- 
UPDATE user
SET name = CASE 
	WHEN id = 1 THEN 'name1'
	WHEN id = 2 THEN 'name2'
	WHEN id = 3 THEN 'name3'
END
WHERE id IN (11, 22, 33, 3)
	AND tenant_id = 1540616714700591104;
```
### 测试用例37
```
原SQL   -------------------------------------------------------------------------- 
SELECT vm.*FROM tbl_vehicle_maintenance vm JOIN tbl_vehicle v ON v.id=vm.vehicle_id AND v.plate LIKE concat('%','test111','%') WHERE vm.deleted=0 AND vm.id IN (
SELECT MAX(vl.id) FROM tbl_vehicle_maintenance vl INNER JOIN (
SELECT vehicle_id AS vid,MAX(created_time) AS time1 FROM tbl_vehicle_maintenance WHERE deleted=0 GROUP BY vehicle_id) vl1 ON vl.vehicle_id=vl1.vid AND vl.created_time=vl1.time1 WHERE vl1.vid IN ('11122','3333') GROUP BY vl.vehicle_id,vl.created_time)
预期SQL -------------------------------------------------------------------------- 
SELECT vm.*
FROM tbl_vehicle_maintenance vm
	JOIN tbl_vehicle v
	ON v.id = vm.vehicle_id
		AND v.plate LIKE concat('%', 'test111', '%')
		AND v.tenant_id = 1540616714700591104
WHERE vm.deleted = 0
	AND vm.id IN (
		SELECT MAX(vl.id)
		FROM tbl_vehicle_maintenance vl
			INNER JOIN (
				SELECT vehicle_id AS vid, MAX(created_time) AS time1
				FROM tbl_vehicle_maintenance
				WHERE deleted = 0
					AND tenant_id = 1540616714700591104
				GROUP BY vehicle_id
			) vl1
			ON vl.vehicle_id = vl1.vid
				AND vl.created_time = vl1.time1
				AND vl1.tenant_id = 1540616714700591104
		WHERE vl1.vid IN ('11122', '3333')
			AND vl.tenant_id = 1540616714700591104
		GROUP BY vl.vehicle_id, vl.created_time
	)
	AND vm.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT vm.*
FROM tbl_vehicle_maintenance vm
	JOIN tbl_vehicle v
	ON v.id = vm.vehicle_id
		AND v.plate LIKE concat('%', 'test111', '%')
		AND v.tenant_id = 1540616714700591104
WHERE vm.deleted = 0
	AND vm.id IN (
		SELECT MAX(vl.id)
		FROM tbl_vehicle_maintenance vl
			INNER JOIN (
				SELECT vehicle_id AS vid, MAX(created_time) AS time1
				FROM tbl_vehicle_maintenance
				WHERE deleted = 0
					AND tenant_id = 1540616714700591104
				GROUP BY vehicle_id
			) vl1
			ON vl.vehicle_id = vl1.vid
				AND vl.created_time = vl1.time1
				AND vl1.tenant_id = 1540616714700591104
		WHERE vl1.vid IN ('11122', '3333')
			AND vl.tenant_id = 1540616714700591104
		GROUP BY vl.vehicle_id, vl.created_time
	)
	AND vm.tenant_id = 1540616714700591104
```
### 测试用例38
```
原SQL   -------------------------------------------------------------------------- 
SELECT t2.*FROM (
SELECT @r AS _id,(
SELECT @r :=parent_id FROM tbl_dept WHERE id=_id) AS parent_id,@s :=@s+1 AS sort FROM (
SELECT @r :=32,@s :=0) temp,tbl_dept WHERE @r> 0) temp1 JOIN tbl_dept t2 ON temp1._id=t2.id AND t2.cp_delete=0 ORDER BY temp1.sort DESC
预期SQL -------------------------------------------------------------------------- 
SELECT t2.*
FROM (
	SELECT @r AS _id
		, (
			SELECT @r := parent_id
			FROM tbl_dept
			WHERE id = _id
				AND tenant_id = 1540616714700591104
		) AS parent_id, @s := @s + 1 AS sort
	FROM (
		SELECT @r := 32, @s := 0
	) temp
		CROSS JOIN tbl_dept ON tenant_id = 1540616714700591104
	WHERE @r > 0
) temp1
	JOIN tbl_dept t2
	ON temp1._id = t2.id
		AND t2.cp_delete = 0
		AND t2.tenant_id = 1540616714700591104
WHERE temp1.tenant_id = 1540616714700591104
ORDER BY temp1.sort DESC
结果SQL -------------------------------------------------------------------------- 
SELECT t2.*
FROM (
	SELECT @r AS _id
		, (
			SELECT @r := parent_id
			FROM tbl_dept
			WHERE id = _id
				AND tenant_id = 1540616714700591104
		) AS parent_id, @s := @s + 1 AS sort
	FROM (
		SELECT @r := 32, @s := 0
	) temp
		CROSS JOIN tbl_dept ON tenant_id = 1540616714700591104
	WHERE @r > 0
) temp1
	JOIN tbl_dept t2
	ON temp1._id = t2.id
		AND t2.cp_delete = 0
		AND t2.tenant_id = 1540616714700591104
WHERE temp1.tenant_id = 1540616714700591104
ORDER BY temp1.sort DESC
```
### 测试用例39
```
原SQL   -------------------------------------------------------------------------- 
SELECT id, name,tenant_id FROM role temp
预期SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role temp
结果SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role temp
```
### 测试用例40
```
原SQL   -------------------------------------------------------------------------- 
SELECT *
        from
                (SELECT * from test_t1) a 
                LEFT JOIN test_t2 pd ON a.depository_id = pd.id
                LEFT JOIN test_t3 pi ON a.order_no = pi.order_no
        ORDER BY a.part_no
预期SQL -------------------------------------------------------------------------- 
SELECT *
FROM (
	SELECT *
	FROM test_t1
	WHERE tenant_id = 1540616714700591104
) a
	LEFT JOIN test_t2 pd
	ON a.depository_id = pd.id
		AND pd.tenant_id = 1540616714700591104
	LEFT JOIN test_t3 pi
	ON a.order_no = pi.order_no
		AND pi.tenant_id = 1540616714700591104
WHERE a.tenant_id = 1540616714700591104
ORDER BY a.part_no
结果SQL -------------------------------------------------------------------------- 
SELECT *
FROM (
	SELECT *
	FROM test_t1
	WHERE tenant_id = 1540616714700591104
) a
	LEFT JOIN test_t2 pd
	ON a.depository_id = pd.id
		AND pd.tenant_id = 1540616714700591104
	LEFT JOIN test_t3 pi
	ON a.order_no = pi.order_no
		AND pi.tenant_id = 1540616714700591104
WHERE a.tenant_id = 1540616714700591104
ORDER BY a.part_no
```
### 测试用例41
```
原SQL   -------------------------------------------------------------------------- 
SELECT *
        from
                (SELECT * from act_test_t1) a 
                LEFT JOIN test_t2 pd ON a.depository_id = pd.id
                LEFT JOIN test_t3 pi ON a.order_no = pi.order_no
        ORDER BY a.part_no
预期SQL -------------------------------------------------------------------------- 
SELECT *
FROM (
	SELECT *
	FROM act_test_t1
) a
	LEFT JOIN test_t2 pd
	ON a.depository_id = pd.id
		AND pd.tenant_id = 1540616714700591104
	LEFT JOIN test_t3 pi
	ON a.order_no = pi.order_no
		AND pi.tenant_id = 1540616714700591104
WHERE a.tenant_id = 1540616714700591104
ORDER BY a.part_no
结果SQL -------------------------------------------------------------------------- 
SELECT *
FROM (
	SELECT *
	FROM act_test_t1
) a
	LEFT JOIN test_t2 pd
	ON a.depository_id = pd.id
		AND pd.tenant_id = 1540616714700591104
	LEFT JOIN test_t3 pi
	ON a.order_no = pi.order_no
		AND pi.tenant_id = 1540616714700591104
WHERE a.tenant_id = 1540616714700591104
ORDER BY a.part_no
```
### 测试用例42
```
原SQL   -------------------------------------------------------------------------- 
DELETE a 
FROM
	act_test_t1 a
	JOIN act_test_t2 b ON a.message_id = b.message_id 
WHERE
	b.test_id = '92fa9ed3-b0f8-11ee-9df6-f21898798332'
预期SQL -------------------------------------------------------------------------- 
DELETE a
FROM act_test_t1 a
	JOIN act_test_t2 b ON a.message_id = b.message_id
WHERE b.test_id = '92fa9ed3-b0f8-11ee-9df6-f21898798332'
结果SQL -------------------------------------------------------------------------- 
DELETE a
FROM act_test_t1 a
	JOIN act_test_t2 b ON a.message_id = b.message_id
WHERE b.test_id = '92fa9ed3-b0f8-11ee-9df6-f21898798332'
```
### 测试用例43
```
原SQL   -------------------------------------------------------------------------- 
SELECT t.* FROM (
	SELECT u.username FROM `user`  u
	union 
	SELECT a.username FROM account a
) t
预期SQL -------------------------------------------------------------------------- 
SELECT t.*
FROM (
	SELECT u.username
	FROM `user` u
	WHERE u.tenant_id = 1540616714700591104
	UNION
	SELECT a.username
	FROM account a
	WHERE a.tenant_id = 1540616714700591104
) t
结果SQL -------------------------------------------------------------------------- 
SELECT t.*
FROM (
	SELECT u.username
	FROM `user` u
	WHERE u.tenant_id = 1540616714700591104
	UNION
	SELECT a.username
	FROM account a
	WHERE a.tenant_id = 1540616714700591104
) t
```
### 测试用例44
```
原SQL   -------------------------------------------------------------------------- 
SELECT t.* FROM (
		 SELECT u.username FROM `user`  u
			union 
			SELECT a.username FROM account a
) t JOIN  role r ON r.id = t.role_id
预期SQL -------------------------------------------------------------------------- 
SELECT t.*
FROM (
	SELECT u.username
	FROM `user` u
	WHERE u.tenant_id = 1540616714700591104
	UNION
	SELECT a.username
	FROM account a
	WHERE a.tenant_id = 1540616714700591104
) t
	JOIN role r
	ON r.id = t.role_id
		AND r.tenant_id = 1540616714700591104
WHERE t.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT t.*
FROM (
	SELECT u.username
	FROM `user` u
	WHERE u.tenant_id = 1540616714700591104
	UNION
	SELECT a.username
	FROM account a
	WHERE a.tenant_id = 1540616714700591104
) t
	JOIN role r
	ON r.id = t.role_id
		AND r.tenant_id = 1540616714700591104
WHERE t.tenant_id = 1540616714700591104
```
### 测试用例45
```
原SQL   -------------------------------------------------------------------------- 
select a,b from test1 temp where temp.a = 'a' AND temp.id in(
		 SELECT u.id FROM `user`  u
			union 
			SELECT a.id FROM account a
)
预期SQL -------------------------------------------------------------------------- 
SELECT a, b
FROM test1 temp
WHERE temp.a = 'a'
	AND temp.id IN (
		SELECT u.id
		FROM `user` u
		WHERE u.tenant_id = 1540616714700591104
		UNION
		SELECT a.id
		FROM account a
		WHERE a.tenant_id = 1540616714700591104
	)
结果SQL -------------------------------------------------------------------------- 
SELECT a, b
FROM test1 temp
WHERE temp.a = 'a'
	AND temp.id IN (
		SELECT u.id
		FROM `user` u
		WHERE u.tenant_id = 1540616714700591104
		UNION
		SELECT a.id
		FROM account a
		WHERE a.tenant_id = 1540616714700591104
	)
```
### 测试用例46
```
原SQL   -------------------------------------------------------------------------- 
SELECT
	u.*,
	r.id AS r_id,
	r.NAME AS r_name 
FROM
	`user` u
	JOIN user_role ur ON ur.user_id = u.id
	JOIN role r ON r.id = ur.role_id 
	AND u.id = 22
	JOIN menu m ON m.role_id = r.id
	JOIN menut mt ON mt.role_id = m.id
	JOIN menur mt2 ON mt2.role_id = m.id
预期SQL -------------------------------------------------------------------------- 
SELECT u.*, r.id AS r_id, r.NAME AS r_name
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
	JOIN role r
	ON r.id = ur.role_id
		AND u.id = 22
		AND r.tenant_id = 1540616714700591104
	JOIN menu m
	ON m.role_id = r.id
		AND m.tenant_id = 1540616714700591104
	JOIN menut mt
	ON mt.role_id = m.id
		AND mt.tenant_id = 1540616714700591104
	JOIN menur mt2
	ON mt2.role_id = m.id
		AND mt2.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT u.*, r.id AS r_id, r.NAME AS r_name
FROM `user` u
	JOIN user_role ur
	ON ur.user_id = u.id
		AND ur.tenant_id = 1540616714700591104
	JOIN role r
	ON r.id = ur.role_id
		AND u.id = 22
		AND r.tenant_id = 1540616714700591104
	JOIN menu m
	ON m.role_id = r.id
		AND m.tenant_id = 1540616714700591104
	JOIN menut mt
	ON mt.role_id = m.id
		AND mt.tenant_id = 1540616714700591104
	JOIN menur mt2
	ON mt2.role_id = m.id
		AND mt2.tenant_id = 1540616714700591104
WHERE u.tenant_id = 1540616714700591104
```
### 测试用例47
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO role SELECT * FROM role_test
预期SQL -------------------------------------------------------------------------- 
INSERT INTO role
SELECT *
FROM role_test
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
INSERT INTO role
SELECT *
FROM role_test
WHERE tenant_id = 1540616714700591104
```
### 测试用例48
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO role SELECT id,`name`,tenant_id FROM role_test
预期SQL -------------------------------------------------------------------------- 
INSERT INTO role
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
INSERT INTO role
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
```
### 测试用例49
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO role SELECT id,`name` FROM role_test
预期SQL -------------------------------------------------------------------------- 
INSERT INTO role
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
INSERT INTO role
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
```
### 测试用例50
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO role (id,`name`) SELECT id,`name`,tenant_id FROM role_test
预期SQL -------------------------------------------------------------------------- 
INSERT INTO role (id, `name`, tenant_id)
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
INSERT INTO role (id, `name`, tenant_id)
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
```
### 测试用例51
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO role (id,`name`) SELECT id,`name` FROM role_test
预期SQL -------------------------------------------------------------------------- 
INSERT INTO role (id, `name`, tenant_id)
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
INSERT INTO role (id, `name`, tenant_id)
SELECT id, `name`, tenant_id
FROM role_test
WHERE tenant_id = 1540616714700591104
```
### 测试用例52
```
原SQL   -------------------------------------------------------------------------- 
SELECT id, name,tenant_id FROM role;SELECT id, name,tenant_id FROM role
预期SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1540616714700591104;SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1540616714700591104;SELECT id, name, tenant_id
FROM role
WHERE tenant_id = 1540616714700591104
```
### 测试用例53
```
原SQL   -------------------------------------------------------------------------- 
INSERT INTO role (id, `name`, tenant_id)
SELECT rt.id, rt.`name`, rt.tenant_id
FROM role_test rt JOIN user_role ur ON ur.role_id = rt.id AND ur.user_id = 1
预期SQL -------------------------------------------------------------------------- 
INSERT INTO role (id, `name`, tenant_id)
SELECT rt.id, rt.`name`, rt.tenant_id
FROM role_test rt
	JOIN user_role ur
	ON ur.role_id = rt.id
		AND ur.user_id = 1
		AND ur.tenant_id = 1540616714700591104
WHERE rt.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
INSERT INTO role (id, `name`, tenant_id)
SELECT rt.id, rt.`name`, rt.tenant_id
FROM role_test rt
	JOIN user_role ur
	ON ur.role_id = rt.id
		AND ur.user_id = 1
		AND ur.tenant_id = 1540616714700591104
WHERE rt.tenant_id = 1540616714700591104
```
### 测试用例54
```
原SQL   -------------------------------------------------------------------------- 
UPDATE role m
		JOIN role1 t ON m.id = t.test_id
		JOIN role2 t1 ON t1.id = t.test_id
		JOIN role3 t2 ON t2.id = t.test_id
		JOIN role4 t3 ON t3.id = t.test_id
		SET m.numb = m.numb + 1,
				t.is_del = 0
WHERE t.is_del = 0 AND t.ddd_id = 111
预期SQL -------------------------------------------------------------------------- 
UPDATE role m
	JOIN role1 t
	ON m.id = t.test_id
		AND t.tenant_id = 1540616714700591104
	JOIN role2 t1
	ON t1.id = t.test_id
		AND t1.tenant_id = 1540616714700591104
	JOIN role3 t2
	ON t2.id = t.test_id
		AND t2.tenant_id = 1540616714700591104
	JOIN role4 t3
	ON t3.id = t.test_id
		AND t3.tenant_id = 1540616714700591104
SET m.numb = m.numb + 1, t.is_del = 0
WHERE t.is_del = 0
	AND t.ddd_id = 111
	AND m.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
UPDATE role m
	JOIN role1 t
	ON m.id = t.test_id
		AND t.tenant_id = 1540616714700591104
	JOIN role2 t1
	ON t1.id = t.test_id
		AND t1.tenant_id = 1540616714700591104
	JOIN role3 t2
	ON t2.id = t.test_id
		AND t2.tenant_id = 1540616714700591104
	JOIN role4 t3
	ON t3.id = t.test_id
		AND t3.tenant_id = 1540616714700591104
SET m.numb = m.numb + 1, t.is_del = 0
WHERE t.is_del = 0
	AND t.ddd_id = 111
	AND m.tenant_id = 1540616714700591104
```
### 测试用例55
```
原SQL   -------------------------------------------------------------------------- 
DELETE FROM  test_table sp  LEFT JOIN test_table1 re ON sp.id = re.data_id  LEFT JOIN test_table2 sr ON sr.id = re.role_id  LEFT JOIN test_table3 sr1 ON sr1.id = re.role_id  LEFT JOIN test_table4 sr2 ON sr2.id = re.role_id WHERE
 sr.id =1
预期SQL -------------------------------------------------------------------------- 
DELETE FROM test_table sp
	LEFT JOIN test_table1 re
	ON sp.id = re.data_id
		AND re.tenant_id = 1540616714700591104
	LEFT JOIN test_table2 sr
	ON sr.id = re.role_id
		AND sr.tenant_id = 1540616714700591104
	LEFT JOIN test_table3 sr1
	ON sr1.id = re.role_id
		AND sr1.tenant_id = 1540616714700591104
	LEFT JOIN test_table4 sr2
	ON sr2.id = re.role_id
		AND sr2.tenant_id = 1540616714700591104
WHERE sr.id = 1
	AND sp.tenant_id = 1540616714700591104
结果SQL -------------------------------------------------------------------------- 
DELETE FROM test_table sp
	LEFT JOIN test_table1 re
	ON sp.id = re.data_id
		AND re.tenant_id = 1540616714700591104
	LEFT JOIN test_table2 sr
	ON sr.id = re.role_id
		AND sr.tenant_id = 1540616714700591104
	LEFT JOIN test_table3 sr1
	ON sr1.id = re.role_id
		AND sr1.tenant_id = 1540616714700591104
	LEFT JOIN test_table4 sr2
	ON sr2.id = re.role_id
		AND sr2.tenant_id = 1540616714700591104
WHERE sr.id = 1
	AND sp.tenant_id = 1540616714700591104
```