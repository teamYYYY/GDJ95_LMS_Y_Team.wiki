{{#useStudent}}
			        <!-- 학생 기능 사용할 헤더 메뉴 -->
				        <!-- 수강신청 -->
				    <a href="/courseListForEnrollment"
				       class="flex items-center gap-2 py-4
				              {{#nav_enrollment}}{{nav_enrollment}}{{/nav_enrollment}}
				              text-gray-600 hover:text-blue-600 font-medium 
				              border-b-2 border-transparent hover:border-blue-600 transition">
				        <i class="fa-solid fa-book-open"></i> 수강신청
				    </a>
				
				    <!-- 수강신청 내역 -->
				    <a href="/enrollmentList"
				       class="flex items-center gap-2 py-4
				              {{#nav_enrollmentList}}{{nav_enrollmentList}}{{/nav_enrollmentList}}
				              text-gray-600 hover:text-blue-600 font-medium 
				              border-b-2 border-transparent hover:border-blue-600 transition">
				        <i class="fa-solid fa-list-check"></i> 수강신청 내역
				    </a>
				
				    <!-- 내 수강과목 -->
					<a href="/myCourses"
					   class="flex items-center gap-2 py-4
					          {{#nav_myCourses}}{{nav_myCourses}}{{/nav_myCourses}}
					          text-gray-600 hover:text-blue-600 font-medium 
					          border-b-2 border-transparent hover:border-blue-600 transition">
					    <i class="fa-solid fa-chalkboard-user"></i> 내 수강과목
					</a>
	
				    <!-- 내 시간표 -->
				    <a href="/studentTimetable"
				       class="flex items-center gap-2 py-4
				              {{#nav_timetable}}{{nav_timetable}}{{/nav_timetable}}
				              text-gray-600 hover:text-blue-600 font-medium 
				              border-b-2 border-transparent hover:border-blue-600 transition">
				        <i class="fa-solid fa-table"></i> 내 시간표
				    </a>
			        {{/useStudent}}