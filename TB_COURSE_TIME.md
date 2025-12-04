CREATE TABLE `tb_course_time` (
	`course_time_no` INT NOT NULL AUTO_INCREMENT COMMENT '강의시간번호',
	`professor_user_no` INT NOT NULL COMMENT '담당교수',
	`course_no` INT NOT NULL COMMENT '강의번호',
	`course_time_yoil` TINYINT NULL DEFAULT NULL COMMENT '1=월~7=일',
	`course_time_start` INT NULL DEFAULT NULL COMMENT '시작 교시',
	`course_time_end` INT NULL DEFAULT NULL COMMENT '종료 교시',
	`createdate` DATETIME NOT NULL DEFAULT (CURRENT_TIMESTAMP) COMMENT '생성일자',
	`updatedate` DATETIME NULL DEFAULT NULL COMMENT '수정일자',
	PRIMARY KEY (`course_time_no`) USING BTREE,
	INDEX `FK_COURSE_TIME_PROF` (`professor_user_no`) USING BTREE,
	INDEX `FK_COURSE_TIME_COURSE` (`course_no`) USING BTREE,
	CONSTRAINT `FK_COURSE_TIME_COURSE` FOREIGN KEY (`course_no`) REFERENCES `tb_course` (`course_no`) ON UPDATE NO ACTION ON DELETE NO ACTION,
	CONSTRAINT `FK_COURSE_TIME_PROF` FOREIGN KEY (`professor_user_no`) REFERENCES `tb_sysuser` (`user_no`) ON UPDATE NO ACTION ON DELETE NO ACTION
)
COLLATE='utf8mb4_0900_ai_ci'
ENGINE=InnoDB
AUTO_INCREMENT=22
;
