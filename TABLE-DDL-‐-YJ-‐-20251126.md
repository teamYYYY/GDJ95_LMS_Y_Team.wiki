/* ===========================
     STUDENT MODULE DDL FULL SET
     TB_ENROLLMENT
     TB_ASSIGNMENT_SUBMISSION
     TB_COURSE_QUESTION
   =========================== */

/* ---------------------------
    CREATE TB_ENROLLMENT
   --------------------------- */
CREATE TABLE `tb_enrollment` (
  `enrollment_no` INT NOT NULL AUTO_INCREMENT,
  `student_user_no` INT NOT NULL,
  `course_no` INT NOT NULL,
  `enrollment_status` TINYINT NOT NULL DEFAULT 0,
  `createdate` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedate` DATETIME DEFAULT NULL,

  PRIMARY KEY (`enrollment_no`),

  UNIQUE KEY `UQ_ENROLLMENT_STUDENT_COURSE` (`student_user_no`, `course_no`),
  KEY `IDX_ENROLLMENT_STUDENT` (`student_user_no`),
  KEY `IDX_ENROLLMENT_COURSE` (`course_no`),

  CONSTRAINT `FK_ENROLLMENT_STUDENT`
      FOREIGN KEY (`student_user_no`) REFERENCES `tb_sysuser`(`user_no`),

  CONSTRAINT `FK_ENROLLMENT_COURSE`
      FOREIGN KEY (`course_no`) REFERENCES `tb_course`(`course_no`)
)

/* ---------------------------------------------
    CREATE TB_ASSIGNMENT_SUBMISSION
   --------------------------------------------- */
CREATE TABLE `tb_assignment_submission` (
  `assignment_submission_no` INT NOT NULL AUTO_INCREMENT,
  `assignment_no` INT NOT NULL,
  `writer_user_no` INT NOT NULL,
  `assignment_submission_file_url` VARCHAR(255) DEFAULT NULL,
  `assignment_submission_content` TEXT DEFAULT NULL,
  `assignment_score` INT DEFAULT NULL,
  `assignment_submission_status` TINYINT NOT NULL DEFAULT 0,
  `createdate` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updatedate` DATETIME DEFAULT NULL,

  PRIMARY KEY (`assignment_submission_no`),

  KEY `IDX_SUBMISSION_ASSIGNMENT` (`assignment_no`),
  KEY `IDX_SUBMISSION_STUDENT` (`writer_user_no`),

  CONSTRAINT `FK_ASSIGN_SUB_ASSIGN`
      FOREIGN KEY (`assignment_no`)
      REFERENCES `tb_assignment` (`assignment_no`),

  CONSTRAINT `FK_ASSIGN_SUB_STUDENT`
      FOREIGN KEY (`writer_user_no`)
      REFERENCES `tb_sysuser` (`user_no`)
)


/* ---------------------------------------------
    CREATE TB_COURSE_QUESTION
   --------------------------------------------- */
CREATE TABLE `tb_course_question` (
  `course_question_no` INT NOT NULL AUTO_INCREMENT,
  `course_no` INT NOT NULL,
  `writer_user_no` INT NOT NULL,
  `course_question_title` VARCHAR(200) NOT NULL,
  `course_question_content` TEXT DEFAULT NULL,
  `course_question_status` TINYINT NOT NULL,
  `createdate` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (`course_question_no`),

  KEY `IDX_COURSE_QUESTION_COURSE` (`course_no`),
  KEY `IDX_COURSE_QUESTION_WRITER` (`writer_user_no`),

  CONSTRAINT `FK_QUESTION_COURSE`
      FOREIGN KEY (`course_no`)
      REFERENCES `tb_course` (`course_no`),

  CONSTRAINT `FK_QUESTION_WRITER`
      FOREIGN KEY (`writer_user_no`)
      REFERENCES `tb_sysuser` (`user_no`)
)
