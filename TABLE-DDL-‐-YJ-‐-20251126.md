-- =========================================
-- LMS 학생 도메인 DDL 최종본
--   - tb_enrollment             : 수강신청
--   - tb_assignment_submission  : 과제 제출
--   - tb_course_question        : 강의 문의
-- =========================================

SET NAMES utf8mb4;

-- =========================================
-- 1. 수강신청 테이블 : tb_enrollment
-- =========================================
CREATE TABLE `tb_enrollment` (
    `enrollment_no` INT NOT NULL AUTO_INCREMENT COMMENT '수강신청 PK',
    `student_user_no` INT NOT NULL COMMENT '신청한 학생 (tb_sysuser.user_no)',
    `course_no` INT NOT NULL COMMENT '신청한 강의 (tb_course.course_no)',
    `enrollment_status` TINYINT(1) NOT NULL DEFAULT 0 COMMENT '0=ENROLLED(신청), 1=CANCELED(취소)',
    `createdate` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '신청 시간',
    `updatedate` DATETIME NULL DEFAULT NULL COMMENT '상태 변경 시간',
    PRIMARY KEY `PK_TB_ENROLLMENT` (`enrollment_no`),
    UNIQUE KEY `UQ_ENROLLMENT_STUDENT_COURSE` (`student_user_no`, `course_no`),
    KEY `IDX_ENROLLMENT_STUDENT` (`student_user_no`),
    KEY `IDX_ENROLLMENT_COURSE` (`course_no`),
    CONSTRAINT `FK_TB_ENROLLMENT_STUDENT_USER`
        FOREIGN KEY (`student_user_no`) REFERENCES `tb_sysuser`(`user_no`),
    CONSTRAINT `FK_TB_ENROLLMENT_COURSE_NO`
        FOREIGN KEY (`course_no`) REFERENCES `tb_course`(`course_no`)
)
-- =========================================
-- 2. 과제 제출 테이블 : tb_assignment_submission
-- =========================================
CREATE TABLE `tb_assignment_submission` (
    `assignment_submission_no` INT NOT NULL AUTO_INCREMENT COMMENT '과제 제출 PK',
    `assignment_no` INT NOT NULL COMMENT '어떤 과제에 대한 제출인지 (tb_assignment.assignment_no)',
    `writer_user_no` INT NOT NULL COMMENT '제출한 학생 (tb_sysuser.user_no)',
    `assignment_submission_file_url` VARCHAR(255) NULL DEFAULT NULL COMMENT '업로드된 제출 파일 경로',
    `assignment_submission_content` TEXT NULL COMMENT '텍스트로 작성한 답안/요약',
    `assignment_score` INT NULL DEFAULT NULL COMMENT '채점 점수',
    `assignment_submission_status` TINYINT(1) NOT NULL DEFAULT 0 COMMENT '0=제출, 1=미제출(또는 취소)',
    `createdate` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '제출 일시',
    `updatedate` DATETIME NULL DEFAULT NULL COMMENT '재제출/수정 시각',
    PRIMARY KEY `PK_TB_ASSIGNMENT_SUBMISSION` (`assignment_submission_no`),
    -- 하나의 과제 + 하나의 학생 = 한 번만 제출 가능
    UNIQUE KEY `UQ_SUBMISSION_ASSIGNMENT_STUDENT` (`assignment_no`, `writer_user_no`),
    -- 과제별 제출 목록 조회용
    KEY `IDX_SUBMISSION_ASSIGNMENT` (`assignment_no`),
    -- 학생별 제출 목록 조회용
    KEY `IDX_SUBMISSION_STUDENT` (`writer_user_no`),
    CONSTRAINT `FK_TB_SUBMISSION_ASSIGNMENT_NO`
        FOREIGN KEY (`assignment_no`) REFERENCES `tb_assignment`(`assignment_no`),
    CONSTRAINT `FK_TB_SUBMISSION_STUDENT_USER`
        FOREIGN KEY (`writer_user_no`) REFERENCES `tb_sysuser`(`user_no`)
)

-- =========================================
-- 3. 강의 문의사항 테이블 : tb_course_question
-- =========================================
CREATE TABLE `tb_course_question` (
    `course_question_no` INT NOT NULL AUTO_INCREMENT COMMENT '문의 PK',
    `course_no` INT NOT NULL COMMENT '어떤 과목의 문의인지 (tb_course.course_no)',
    `writer_user_no` INT NOT NULL COMMENT '작성 학생 (tb_sysuser.user_no)',
    `course_question_title` VARCHAR(200) NOT NULL COMMENT '문의 제목',
    `course_question_content` TEXT NULL COMMENT '문의 내용',
    `course_question_status` TINYINT(1) NOT NULL DEFAULT 0 COMMENT '0=미답변, 1=답변완료',
    `createdate` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '등록일',
    `updatedate` DATETIME NULL DEFAULT NULL COMMENT '수정일(답변/수정 시)',
    PRIMARY KEY `PK_TB_COURSE_QUESTION` (`course_question_no`),
    KEY `IDX_COURSE_QUESTION_COURSE` (`course_no`),
    KEY `IDX_COURSE_QUESTION_WRITER` (`writer_user_no`),
    CONSTRAINT `FK_TB_COURSE_QUESTION_COURSE_NO`
        FOREIGN KEY (`course_no`) REFERENCES `tb_course`(`course_no`),
    CONSTRAINT `FK_TB_COURSE_QUESTION_WRITER_USER`
        FOREIGN KEY (`writer_user_no`) REFERENCES `tb_sysuser`(`user_no`)
)