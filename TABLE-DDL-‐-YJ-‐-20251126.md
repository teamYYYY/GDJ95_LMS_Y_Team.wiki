---------------------------------------------
-- 1) TB_ENROLLMENT (수강신청)
---------------------------------------------
CREATE TABLE `tb_enrollment` (
  `enrollment_no` int NOT NULL AUTO_INCREMENT COMMENT '수강신청 번호',
  `student_user_no` int NOT NULL COMMENT '학생 번호',
  `course_no` int NOT NULL COMMENT '강의 번호',
  `enrollment_status` tinyint NOT NULL DEFAULT '0' COMMENT '0=신청, 1=취소',
  `createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '신청일',
  `updatedate` datetime DEFAULT NULL COMMENT '변경일',

  PRIMARY KEY (`enrollment_no`),

  UNIQUE KEY `UQ_ENROLLMENT_STUDENT_COURSE`
    (`student_user_no`, `course_no`),

  KEY `IDX_ENROLLMENT_STUDENT`
    (`student_user_no`),

  KEY `IDX_ENROLLMENT_COURSE`
    (`course_no`),

  CONSTRAINT `FK_ENROLLMENT_STUDENT`
      FOREIGN KEY (`student_user_no`)
      REFERENCES `tb_sysuser` (`user_no`),

  CONSTRAINT `FK_ENROLLMENT_COURSE`
      FOREIGN KEY (`course_no`)
      REFERENCES `tb_course` (`course_no`)
)


---------------------------------------------
-- 2) TB_ASSIGNMENT (과제)
---------------------------------------------
CREATE TABLE `tb_assignment` (
  `assignment_no` int NOT NULL AUTO_INCREMENT COMMENT '과제 번호',
  `course_no` int NOT NULL COMMENT '강의 번호',
  `assignment_title` varchar(200) NOT NULL COMMENT '과제 제목',
  `assignment_description` text COMMENT '과제 설명',
  `assignment_due_date` datetime NOT NULL COMMENT '마감일',
  `assignment_status` tinyint NOT NULL COMMENT '0=진행중, 1=마감',
  `createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '등록일',
  `updatedate` datetime DEFAULT NULL COMMENT '수정일',

  PRIMARY KEY (`assignment_no`),

  KEY `IDX_ASSIGNMENT_COURSE`
    (`course_no`),

  KEY `IDX_ASSIGNMENT_DUE`
    (`assignment_due_date`),

  CONSTRAINT `FK_ASSIGNMENT_COURSE`
      FOREIGN KEY (`course_no`)
      REFERENCES `tb_course` (`course_no`)
)


---------------------------------------------
-- 3) TB_ASSIGNMENT_SUBMISSION (과제 제출)
---------------------------------------------
CREATE TABLE `tb_assignment_submission` (
  `assignment_submission_no` int NOT NULL AUTO_INCREMENT COMMENT '제출 번호',
  `assignment_no` int NOT NULL COMMENT '과제 번호',
  `writer_user_no` int NOT NULL COMMENT '제출한 학생 번호',
  `assignment_submission_file_url` varchar(255) DEFAULT NULL COMMENT '제출 파일 URL',
  `assignment_submission_content` text COMMENT '텍스트 제출 내용',
  `assignment_score` int DEFAULT NULL COMMENT '점수',
  `assignment_submission_status` tinyint NOT NULL DEFAULT '0' COMMENT '0=제출, 1=미제출',
  `createdate` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '등록일',
  `updatedate` datetime DEFAULT NULL COMMENT '수정일',

  PRIMARY KEY (`assignment_submission_no`),

  KEY `IDX_SUBMISSION_ASSIGNMENT`
    (`assignment_no`),

  KEY `IDX_SUBMISSION_STUDENT`
    (`writer_user_no`),

  CONSTRAINT `FK_ASSIGN_SUB_ASSIGNMENT`
      FOREIGN KEY (`assignment_no`)
      REFERENCES `tb_assignment` (`assignment_no`),

  CONSTRAINT `FK_ASSIGN_SUB_STUDENT`
      FOREIGN KEY (`writer_user_no`)
      REFERENCES `tb_sysuser` (`user_no`)
)
