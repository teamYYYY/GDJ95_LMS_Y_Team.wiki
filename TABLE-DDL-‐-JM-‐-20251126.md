**# TABEL DDL_JM**


***


CREATE TABLE `tb_dept` (
  `dept_code` varchar(10) NOT NULL,
  `dept_name` varchar(100) NOT NULL,
  `dept_createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`dept_code`)
)

CREATE TABLE `tb_notice` (
  `university_notice_no` int NOT NULL AUTO_INCREMENT,
  `university_notice_title` varchar(200) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `university_notice_content` text CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci,
  `writer_user_no` int NOT NULL,
  `university_notice_createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`university_notice_no`),
  KEY `fk_notice_writer` (`writer_user_no`),
  CONSTRAINT `fk_notice_writer` FOREIGN KEY (`writer_user_no`) REFERENCES `tb_sysuser` (`user_no`)
)

CREATE TABLE `tb_sys_auth` (
  `auth_code` varchar(20) NOT NULL,
  `auth_name` varchar(50) NOT NULL,
  `auth_createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`auth_code`)
)

CREATE TABLE `tb_sysuser_grade` (
  `grade_code` tinyint NOT NULL,
  `grade_name` varchar(50) NOT NULL,
  `grade_createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`grade_code`)
)

CREATE TABLE `tb_sysuser_position` (
  `position_code` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `position_name` varchar(50) NOT NULL,
  `position_createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`position_code`)
)

CREATE TABLE `tb_sysuser_status` (
  `status_code` varchar(20) NOT NULL,
  `status_name` varchar(50) NOT NULL,
  `status_createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`status_code`)
)

CREATE TABLE `tb_sysuser` (
  `user_no` int NOT NULL AUTO_INCREMENT,
  `user_id` varchar(30) NOT NULL,
  `user_auth` varchar(20) NOT NULL,
  `user_status` varchar(20) NOT NULL,
  `user_name` varchar(50) NOT NULL,
  `user_password` varchar(255) NOT NULL,
  `user_email` varchar(100) NOT NULL,
  `user_phone` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `user_birth` date NOT NULL,
  `dept_code` varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `user_grade` tinyint DEFAULT NULL,
  `user_position` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `user_addr` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `user_addr_detail` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `user_zipcode` varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci NOT NULL,
  `user_last_login` datetime DEFAULT NULL,
  `user_login_fail_cnt` int DEFAULT '0',
  `user_createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `user_updatedate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`user_no`),
  UNIQUE KEY `user_id` (`user_id`),
  KEY `fk_sysuser_auth` (`user_auth`),
  KEY `fk_sysuser_status` (`user_status`),
  KEY `fk_sysuser_dept` (`dept_code`),
  KEY `tb_sysuser_tb_sysuser_position_FK` (`user_position`),
  KEY `tb_sysuser_tb_sysuser_grade_FK` (`user_grade`),
  CONSTRAINT `fk_sysuser_auth` FOREIGN KEY (`user_auth`) REFERENCES `tb_sys_auth` (`auth_code`),
  CONSTRAINT `fk_sysuser_dept` FOREIGN KEY (`dept_code`) REFERENCES `tb_dept` (`dept_code`),
  CONSTRAINT `fk_sysuser_status` FOREIGN KEY (`user_status`) REFERENCES `tb_sysuser_status` (`status_code`),
  CONSTRAINT `tb_sysuser_tb_sysuser_grade_FK` FOREIGN KEY (`user_grade`) REFERENCES `tb_sysuser_grade` (`grade_code`) ON DELETE RESTRICT ON UPDATE RESTRICT,
  CONSTRAINT `tb_sysuser_tb_sysuser_position_FK` FOREIGN KEY (`user_position`) REFERENCES `tb_sysuser_position` (`position_code`) ON DELETE RESTRICT ON UPDATE RESTRICT
)


***


더미데이터 라인


***


/*--------------------------------tb_sys_auth----------------------------------------*/

-- A001 : 관리자 / G001 : 일반직원 / P001 : 교수 / S001 : 학생
select * from tb_sys_auth;
insert into tb_sys_auth (auth_code, auth_name, auth_createdate ) values 
('A001', '관리자', CURRENT_TIMESTAMP), 
('S001', '학생', CURRENT_TIMESTAMP), 
('P001', '교수', CURRENT_TIMESTAMP), 
('G001', '일반직원', CURRENT_TIMESTAMP);
commit;

/*----------------------------------tb_sysuser_status--------------------------------------*/

-- 0 : 사용대기 / 1 : 사용중 / 2 : 미사용 / 3 : 폐지
select * from tb_sysuser_status;
insert into tb_sysuser_status (status_code, status_name, status_createdate) values 
('0', '사용대기', CURRENT_TIMESTAMP),
('1', '사용중', CURRENT_TIMESTAMP),
('2', '미사용', CURRENT_TIMESTAMP),
('3', '폐지', CURRENT_TIMESTAMP);
commit;

/*----------------------------------tb_dept--------------------------------------*/

-- A1001 : 시각디자인학과, D1001 : 교무처, E1001 : 컴퓨터 공학과
select * from tb_dept;
INSERT INTO tb_dept (dept_code, dept_name, dept_createdate) VALUES
-- 행정 부서 (Department) 5개
('D1001', '교무처', CURRENT_TIMESTAMP),
('D1002', '학생처', CURRENT_TIMESTAMP),
('D1003', '총무처', CURRENT_TIMESTAMP),
('D1004', '기획처', CURRENT_TIMESTAMP),
('D1005', '입학관리본부', CURRENT_TIMESTAMP),
-- M: 문과 (인문사회) 8개
('M1001', '국어국문학과', CURRENT_TIMESTAMP),
('M1002', '영어영문학과', CURRENT_TIMESTAMP),
('M1003', '역사학과', CURRENT_TIMESTAMP),
('M1004', '경영학과', CURRENT_TIMESTAMP),
('M1005', '경제학과', CURRENT_TIMESTAMP),
('M1006', '법학과', CURRENT_TIMESTAMP),
('M1007', '사회복지학과', CURRENT_TIMESTAMP),
('M1008', '심리학과', CURRENT_TIMESTAMP),
-- N: 자연계 (자연과학) 5개
('N1001', '수학과', CURRENT_TIMESTAMP),
('N1002', '물리학과', CURRENT_TIMESTAMP),
('N1003', '화학과', CURRENT_TIMESTAMP),
('N1004', '생명과학과', CURRENT_TIMESTAMP),
('N1005', '통계학과', CURRENT_TIMESTAMP),
-- E: 이공계 (공학 중심) 8개
('E1001', '컴퓨터공학과', CURRENT_TIMESTAMP),
('E1002', '전자공학과', CURRENT_TIMESTAMP),
('E1003', '기계공학과', CURRENT_TIMESTAMP),
('E1004', '건축학과', CURRENT_TIMESTAMP),
('E1005', '화학공학과', CURRENT_TIMESTAMP),
('E1006', '산업공학과', CURRENT_TIMESTAMP),
('E1007', '신소재공학과', CURRENT_TIMESTAMP),
('E1008', '정보통신공학과', CURRENT_TIMESTAMP),
-- H: 보건/의약 2개
('H1001', '간호학과', CURRENT_TIMESTAMP),
('H1002', '의생명과학과', CURRENT_TIMESTAMP),
-- A: 예체능 2개
('A1001', '시각디자인학과', CURRENT_TIMESTAMP),
('A1002', '음악학과', CURRENT_TIMESTAMP);
commit;

/*----------------------------------tb_sysuser_position--------------------------------------*/

select * from tb_sysuser_position;

-- S101 재학생, 
INSERT INTO tb_sysuser_position (position_code, position_name, position_createdate) VALUES
-- S: 학생 관련 (7개)
('S101', '재학생', CURRENT_TIMESTAMP),
('S102', '휴학생', CURRENT_TIMESTAMP),
('S103', '복학생', CURRENT_TIMESTAMP),
('S104', '수료생', CURRENT_TIMESTAMP),
('S105', '졸업생', CURRENT_TIMESTAMP),
('S106', '자퇴생', CURRENT_TIMESTAMP),
('S107', '편입생', CURRENT_TIMESTAMP),
('S108', '퇴학생', CURRENT_TIMESTAMP),

-- D: 행정/직원 관련 (8개)
('D101', '행정처 직원', CURRENT_TIMESTAMP),
('D102', '교무처 주무관', CURRENT_TIMESTAMP),
('D103', '학생처 직원', CURRENT_TIMESTAMP),
('D104', '전산실 직원', CURRENT_TIMESTAMP),
('D105', '계약직원', CURRENT_TIMESTAMP),
('D106', '시설관리 직원', CURRENT_TIMESTAMP),
('D107', '팀장', CURRENT_TIMESTAMP),
('D108', '총장', CURRENT_TIMESTAMP),

-- P: 교수 관련 (5개)
('P101', '전임교수', CURRENT_TIMESTAMP),
('P102', '시간강사', CURRENT_TIMESTAMP),
('P103', '겸임교수', CURRENT_TIMESTAMP),
('P104', '명예교수', CURRENT_TIMESTAMP),
('P105', '조교', CURRENT_TIMESTAMP);
commit;

/*----------------------------------tb_sysuser_grade--------------------------------------*/

select * from tb_sysuser_grade;

INSERT INTO tb_sysuser_grade (grade_code, grade_name, grade_createdate) values
('001', '1학년', CURRENT_TIMESTAMP),
('002', '2학년', CURRENT_TIMESTAMP),
('003', '3학년', CURRENT_TIMESTAMP),
('004', '4학년', CURRENT_TIMESTAMP);
commit;

/*----------------------------------tb_sysuser--------------------------------------*/

INSERT INTO tb_sysuser (
    user_id, user_auth, user_status, user_name, user_password, user_email, user_phone, user_birth, dept_code, user_grade, user_position, user_addr, user_addr_detail, user_zipcode, user_last_login, user_login_fail_cnt, user_createdate
) VALUES
/* -------------------------------------------------------------------------------------- */
/* 1. 관리자 계정 (1명) - user_grade: NULL */
/* -------------------------------------------------------------------------------------- */
('admin', 'A001', '1', '최고관리자', '1234', 'admin@univ.ac.kr', '01012340000', '1980-01-01', 'D1001', NULL, 'D108', '서울특별시 종로구 대학로 123', '본관 501호', '03079', NOW(), 0, NOW()),

/* -------------------------------------------------------------------------------------- */
/* 2. 교수 계정 (P001) - 10명 (user_grade: NULL) */
/* -------------------------------------------------------------------------------------- */
('P9001', 'P001', '1', '이공학 교수', '1234', 'e_prof_kim@univ.ac.kr', '01012341001', '1975-05-15', 'E1001', NULL, 'P101', '경기도 수원시 영통구 봉영로 1500', '연구동 305호', '16688', NOW(), 0, NOW()),
('P9002', 'P001', '1', '정보통신 교수', '1234', 'p_prof_park@univ.ac.kr', '01012341002', '1978-08-20', 'E1008', NULL, 'P101', '인천광역시 연수구 송도과학로 30', '제2공학관 410호', '21984', NOW(), 0, NOW()),
('P9003', 'P001', '1', '경영학 교수', '1234', 'm_prof_lee@univ.ac.kr', '01012341003', '1969-11-03', 'M1004', NULL, 'P101', '부산광역시 해운대구 센텀중앙로 79', '경영관 203호', '48058', NOW(), 0, NOW()),
('P9004', 'P001', '1', '영어영문 교수', '1234', 'm_prof_choi@univ.ac.kr', '01012341004', '1982-04-25', 'M1002', NULL, 'P102', '대구광역시 수성구 달구벌대로 597', '인문관 105호', '42234', NOW(), 0, NOW()),
('P9005', 'P001', '1', '수학 교수', '1234', 'n_prof_jung@univ.ac.kr', '01012341005', '1973-02-18', 'N1001', NULL, 'P101', '광주광역시 북구 용봉로 77', '자연과학관 312호', '61186', NOW(), 0, NOW()),
('P9006', 'P001', '1', '간호학 교수', '1234', 'h_prof_yoon@univ.ac.kr', '01012341006', '1985-07-07', 'H1001', NULL, 'P101', '대전광역시 유성구 문지로 193', '보건관 502호', '34054', NOW(), 0, NOW()),
('P9007', 'P001', '1', '디자인 강사', '1234', 'a_prof_oh@univ.ac.kr', '01012341007', '1979-12-12', 'A1001', NULL, 'P102', '울산광역시 남구 대학로 93', '예술관 201호', '44610', NOW(), 0, NOW()),
('P9008', 'P001', '2', '화학 강사', '1234', 'n_prof_kwon@univ.ac.kr', '01012341008', '1965-03-30', 'N1003', NULL, 'P103', '제주특별자치도 제주시 제주대학로 102', '제주캠퍼스 5호관', '63243', NOW(), 0, NOW()),
('P9009', 'P001', '1', '법학 명예교수', '1234', 'm_prof_ko@univ.ac.kr', '01012341009', '1955-01-20', 'M1006', NULL, 'P104', '서울특별시 서대문구 이화여대길 52', '법학전문대학원', '03760', NOW(), 0, NOW()),
('P9010', 'P001', '1', '신소재 교수', '1234', 'e_prof_cha@univ.ac.kr', '01012341010', '1988-06-01', 'E1007', NULL, 'P105', '충청남도 아산시 탕정면 선문로221번길 70', '아산캠퍼스', '31460', NOW(), 0, NOW()),

/* -------------------------------------------------------------------------------------- */
/* 3. 학생 계정 (S001) - 50명 (user_grade: 1~4) */
/* -------------------------------------------------------------------------------------- */
-- 재학생 (status: 1, position: S101) 30명
('S20241001', 'S001', '1', '홍길동', '1234', 'hgd@naver.com', '01055551001', '2005-03-01', 'E1001', 1, 'S101', '서울특별시 강남구 테헤란로 152', '101호', '06236', NOW(), 0, NOW()),
('S20232002', 'S001', '1', '김철수', '1234', 'kcs@gmail.com', '01055551002', '2004-05-10', 'M1004', 2, 'S101', '부산광역시 부산진구 동천로 109', '202호', '47209', NOW(), 0, NOW()),
('S20223003', 'S001', '1', '이영희', '1234', 'lyh@daum.net', '01055551003', '2003-09-20', 'N1002', 3, 'S101', '대구광역시 중구 동성로 25', '303호', '41917', NOW(), 0, NOW()),
('S20214004', 'S001', '1', '박지민', '1234', 'pjm@kakao.com', '01055551004', '2002-11-05', 'E1005', 4, 'S101', '인천광역시 남동구 문화서로 28', '404호', '21590', NOW(), 0, NOW()),
('S20241005', 'S001', '1', '최민준', '1234', 'cmj@example.com', '01055551005', '2005-07-12', 'M1001', 1, 'S101', '광주광역시 서구 상무대로 77', '505호', '61962', NOW(), 0, NOW()),
('S20232006', 'S001', '1', '정수아', '1234', 'jsa@example.com', '01055551006', '2004-02-28', 'A1001', 2, 'S101', '대전광역시 서구 둔산로 100', '606호', '35245', NOW(), 0, NOW()),
('S20223007', 'S001', '1', '강하늘', '1234', 'khn@example.com', '01055551007', '2003-10-15', 'H1001', 3, 'S101', '울산광역시 남구 삼산로 10', '707호', '44677', NOW(), 0, NOW()),
('S20214008', 'S001', '1', '윤서준', '1234', 'ysj@example.com', '01055551008', '2002-04-03', 'E1003', 4, 'S101', '경기도 고양시 일산동구 중앙로 1261', '808호', '10408', NOW(), 0, NOW()),
('S20241009', 'S001', '1', '임도윤', '1234', 'idy@example.com', '01055551009', '2005-12-25', 'M1008', 1, 'S101', '강원도 춘천시 공지로 300', '909호', '24289', NOW(), 0, NOW()),
('S20232010', 'S001', '1', '한지우', '1234', 'hjw@example.com', '01055551010', '2004-08-18', 'N1005', 2, 'S101', '충청북도 청주시 흥덕구 2순환로 1000', '1010호', '28116', NOW(), 0, NOW()),
('S20223011', 'S001', '1', '박재범', '1234', 'pb1@example.com', '01055551011', '2003-01-01', 'E1001', 3, 'S101', '서울특별시 서대문구', '111호', '00101', NOW(), 0, NOW()),
('S20214012', 'S001', '1', '김태희', '1234', 'kt2@example.com', '01055551012', '2002-02-02', 'M1004', 4, 'S101', '부산광역시 동래구', '222호', '00202', NOW(), 0, NOW()),
('S20241013', 'S001', '1', '이준호', '1234', 'lj3@example.com', '01055551013', '2005-03-03', 'N1002', 1, 'S101', '대구광역시 서구', '333호', '00303', NOW(), 0, NOW()),
('S20232014', 'S001', '1', '고아라', '1234', 'ka4@example.com', '01055551014', '2004-04-04', 'E1005', 2, 'S101', '인천광역시 부평구', '444호', '00404', NOW(), 0, NOW()),
('S20223015', 'S001', '1', '손흥민', '1234', 'sh5@example.com', '01055551015', '2003-05-05', 'M1001', 3, 'S101', '광주광역시 동구', '555호', '00505', NOW(), 0, NOW()),
('S20214016', 'S001', '1', '아이유', '1234', 'ai6@example.com', '01055551016', '2002-06-06', 'A1001', 4, 'S101', '대전광역시 중구', '666호', '00606', NOW(), 0, NOW()),
('S20241017', 'S001', '1', '현빈', '1234', 'hb7@example.com', '01055551017', '2005-07-07', 'H1001', 1, 'S101', '울산광역시 북구', '777호', '00707', NOW(), 0, NOW()),
('S20232018', 'S001', '1', '송혜교', '1234', 'sh8@example.com', '01055551018', '2004-08-08', 'E1003', 2, 'S101', '경기도 성남시', '888호', '00808', NOW(), 0, NOW()),
('S20223019', 'S001', '1', '이병헌', '1234', 'lb9@example.com', '01055551019', '2003-09-09', 'M1008', 3, 'S101', '강원도 강릉시', '999호', '00909', NOW(), 0, NOW()),
('S20214020', 'S001', '1', '김연아', '1234', 'ky0@example.com', '01055551020', '2002-10-10', 'N1005', 4, 'S101', '충청북도 제천시', '1000호', '01010', NOW(), 0, NOW()),
('S20241021', 'S001', '1', '이정재', '1234', 'lj1@example.com', '01055551021', '2005-11-11', 'E1002', 1, 'S101', '전라북도 전주시', '1111호', '01111', NOW(), 0, NOW()),
('S20232022', 'S001', '1', '정우성', '1234', 'jw2@example.com', '01055551022', '2004-12-12', 'M1006', 2, 'S101', '경상북도 포항시', '1222호', '01212', NOW(), 0, NOW()),
('S20223023', 'S001', '1', '전지현', '1234', 'jj3@example.com', '01055551023', '2003-01-20', 'N1004', 3, 'S101', '전라남도 순천시', '1333호', '01313', NOW(), 0, NOW()),
('S20214024', 'S001', '1', '이효리', '1234', 'lh4@example.com', '01055551024', '2002-02-28', 'H1002', 4, 'S101', '경상남도 창원시', '1444호', '01414', NOW(), 0, NOW()),
('S20241025', 'S001', '1', '배용준', '1234', 'by5@example.com', '01055551025', '2005-03-30', 'A1002', 1, 'S101', '제주특별자치도 서귀포시', '1555호', '01515', NOW(), 0, NOW()),
('S20232026', 'S001', '1', '권상우', '1234', 'ks6@example.com', '01055551026', '2004-04-10', 'E1004', 2, 'S101', '서울특별시 강서구', '1666호', '01616', NOW(), 0, NOW()),
('S20223027', 'S001', '1', '송승헌', '1234', 'ss7@example.com', '01055551027', '2003-05-20', 'M1007', 3, 'S101', '부산광역시 사하구', '1777호', '01717', NOW(), 0, NOW()),
('S20214028', 'S001', '1', '원빈', '1234', 'wb8@example.com', '01055551028', '2002-06-25', 'N1001', 4, 'S101', '대구광역시 달서구', '1888호', '01818', NOW(), 0, NOW()),
('S20241029', 'S001', '1', '장동건', '1234', 'jd9@example.com', '01055551029', '2005-07-01', 'E1006', 1, 'S101', '인천광역시 계양구', '1999호', '01919', NOW(), 0, NOW()),
('S20232030', 'S001', '1', '고소영', '1234', 'gs0@example.com', '01055551030', '2004-08-15', 'M1003', 2, 'S101', '광주광역시 광산구', '2000호', '02020', NOW(), 0, NOW()),

-- 휴학생 (status: 2, position: S102) 10명
('S20232031', 'S001', '2', '나휴학', '1234', 'nhu@example.com', '01055551031', '2004-03-05', 'M1004', 2, 'S102', '서울특별시 강북구', '휴학신청 완료', '01001', NOW(), 0, NOW()),
('S20223032', 'S001', '2', '도휴학', '1234', 'doh@example.ac.kr', '01055551032', '2003-04-10', 'E1001', 3, 'S102', '부산광역시 해운대구', '군휴학', '01002', NOW(), 0, NOW()),
('S20214033', 'S001', '2', '라휴학', '1234', 'lah@example.net', '01055551033', '2002-05-20', 'N1002', 4, 'S102', '대구광역시 수성구', '개인사유 휴학', '01003', NOW(), 0, NOW()),
('S20241034', 'S001', '2', '마휴학', '1234', 'mah@example.net', '01055551034', '2005-06-01', 'M1002', 1, 'S102', '인천광역시 연수구', '질병휴학', '01004', NOW(), 0, NOW()),
('S20232035', 'S001', '2', '바휴학', '1234', 'bah@example.com', '01055551035', '2004-07-15', 'A1001', 2, 'S102', '광주광역시 북구', '장기 해외여행', '01005', NOW(), 0, NOW()),
('S20223036', 'S001', '2', '사휴학', '1234', 'sah@example.ac.kr', '01055551036', '2003-08-22', 'H1001', 3, 'S102', '대전광역시 유성구', '육아휴학', '01006', NOW(), 0, NOW()),
('S20214037', 'S001', '2', '아휴학', '1234', 'ahh@example.net', '01055551037', '2002-09-09', 'E1003', 4, 'S102', '울산광역시 남구', '등록금 미납 휴학', '01007', NOW(), 0, NOW()),
('S20241038', 'S001', '2', '자휴학', '1234', 'jah@example.net', '01055551038', '2005-10-18', 'M1008', 1, 'S102', '경기도 수원시', '창업 준비', '01008', NOW(), 0, NOW()),
('S20232039', 'S001', '2', '차휴학', '1234', 'chah@example.com', '01055551039', '2004-11-29', 'N1005', 2, 'S102', '강원도 춘천시', '어학연수', '01009', NOW(), 0, NOW()),
('S20223040', 'S001', '2', '카휴학', '1234', 'kahh@example.ac.kr', '01055551040', '2003-12-30', 'E1002', 3, 'S102', '충청북도 청주시', '가사 사정', '01010', NOW(), 0, NOW()),

-- 퇴학생/자퇴생 (status: 3, position: S106, S108) 5명
('S20232041', 'S001', '3', '자퇴생 김', '1234', 'out1@example.com', '01055551041', '2004-01-01', 'M1004', 2, 'S106', '서울특별시 강동구', '자퇴 처리 완료', '02001', NOW(), 0, NOW()),
('S20223042', 'S001', '3', '퇴학생 이', '1234', 'out2@example.ac.kr', '01055551042', '2003-02-02', 'E1001', 3, 'S108', '부산광역시 중구', '징계 퇴학 처리', '02002', NOW(), 0, NOW()),
('S20214043', 'S001', '3', '자퇴생 박', '1234', 'out3@example.net', '01055551043', '2002-03-03', 'N1002', 4, 'S106', '대구광역시 동구', '개인 사정 자퇴', '02003', NOW(), 0, NOW()),
('S20241044', 'S001', '3', '퇴학생 최', '1234', 'out4@example.net', '01055551044', '2005-04-04', 'M1002', 1, 'S108', '인천광역시 서구', '학사 경고 누적', '02004', NOW(), 0, NOW()),
('S20232045', 'S001', '3', '자퇴생 정', '1234', 'out5@example.com', '01055551045', '2004-05-05', 'A1001', 2, 'S106', '광주광역시 남구', '전공 부적합 자퇴', '02005', NOW(), 0, NOW()),

-- 복학생/편입생/수료생 (status: 1, position: S103, S107, S104) 5명
('S20232046', 'S001', '1', '복학생 윤', '1234', 'comeback1@example.com', '01055551046', '2004-06-06', 'H1001', 3, 'S103', '대전광역시 중구', '복학 처리', '03001', NOW(), 0, NOW()),
('S20241047', 'S001', '1', '편입생 임', '1234', 'transfer1@example.ac.kr', '01055551047', '2001-07-07', 'E1003', 3, 'S107', '울산광역시 북구', '3학년 편입', '03002', NOW(), 0, NOW()),
('S20223048', 'S001', '1', '수료생 한', '1234', 'finished1@example.net', '01055551048', '2003-08-08', 'M1008', 4, 'S104', '경기도 용인시', '졸업 요건 충족', '03003', NOW(), 0, NOW()),
('S20214049', 'S001', '1', '복학생 오', '1234', 'comeback2@example.net', '01055551049', '2002-09-09', 'N1005', 4, 'S103', '강원도 원주시', '복학 처리', '03004', NOW(), 0, NOW()),
('S20241050', 'S001', '1', '편입생 구', '1234', 'transfer2@example.com', '01055551050', '2000-10-10', 'E1002', 2, 'S107', '충청북도 충주시', '2학년 편입', '03005', NOW(), 0, NOW()),


/* -------------------------------------------------------------------------------------- */
/* 4. 일반직원 계정 (G001) - 9명 (user_grade: NULL, 부서 코드 D10XX) */
/* -------------------------------------------------------------------------------------- */
('D7001', 'G001', '1', '교무처 주무관', '1234', 'affairs@univ.ac.kr', '01033331001', '1990-01-05', 'D1001', NULL, 'D102', '서울특별시 강남구', '교무과 사무실', '06001', NOW(), 0, NOW()),
('D7002', 'G001', '1', '학생처 직원', '1234', 'student@univ.ac.kr', '01033331002', '1992-03-10', 'D1002', NULL, 'D103', '부산광역시 중구', '학생지원센터', '48002', NOW(), 0, NOW()),
('D7003', 'G001', '1', '총무처 팀장', '1234', 'general@univ.ac.kr', '01033331003', '1985-06-20', 'D1003', NULL, 'D107', '대구광역시 북구', '총무과', '41003', NOW(), 0, NOW()),
('D7004', 'G001', '1', '기획처 직원', '1234', 'planning@univ.ac.kr', '01033331004', '1995-09-01', 'D1004', NULL, 'D101', '인천광역시 남구', '기획팀', '22004', NOW(), 0, NOW()),
('D7005', 'G001', '1', '입학관리 직원', '1234', 'admission@univ.ac.kr', '01033331005', '1993-11-11', 'D1005', NULL, 'D101', '광주광역시 광산구', '입시본부', '62005', NOW(), 0, NOW()),
('D7006', 'G001', '1', '전산실 직원', '1234', 'it_support@univ.ac.kr', '01033331006', '1988-02-28', 'D1004', NULL, 'D104', '대전광역시 동구', '전산실', '34006', NOW(), 0, NOW()),
('D7007', 'G001', '1', '시설관리 계약직', '1234', 'facility@univ.ac.kr', '01033331007', '1998-04-17', 'D1003', NULL, 'D105', '울산광역시 중구', '시설팀', '44007', NOW(), 0, NOW()),
('D7008', 'G001', '1', '교무처 일반직원', '1234', 'staff08@univ.ac.kr', '01033331008', '1991-07-22', 'D1001', NULL, 'D101', '경기도 고양시', '행정동 2층', '10008', NOW(), 0, NOW()),
('D7009', 'G001', '1', '총무처 일반직원', '1234', 'staff09@univ.ac.kr', '01033331009', '1987-10-03', 'D1003', NULL, 'D101', '강원도 춘천시', '별관 1층', '24009', NOW(), 0, NOW());

commit;


