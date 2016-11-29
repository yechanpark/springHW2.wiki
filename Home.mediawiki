 - 프로젝트 설명
spring MVC 패턴을 사용하여 과제2를 수행한 springHW2.

Model, View, Controller, Service, Dao 등을 사용.
<Model>
1. Course.java : 과목 정보
2. SemesterList.java : xxxx학년 x학기 저장 정보

<View>
1. home.jsp : 프로젝트의 첫 화면. 학기별 이수 학점 조회, 이수 구분별 학점 조회, 수강 신청하기, 수강 신청 내역 조회 4가지 기능이 존재.
 - 학기별 이수 학점 조회 : "${pageContext.request.contextPath}/Course/queryCoursesBySemester" URL Request
 - 이수 구분별 학점 조회 : "${pageContext.request.contextPath}/Course/queryCoursesByClassify" URL Request
 - 수강 신청하기 : "${pageContext.request.contextPath}/Request/getRequestableCourses" URL Request
 - 수강 신청 내역 조회 : "${pageContext.request.contextPath}/Request/getRequestableCourses" URL Request

2. queryCoursesBySemester.jsp : 학기별 이수 학점 조회. xxxx학년도, x학기, 해당 학기 총점 , 링크 존재.
링크 클릭 시 xxxx학년도, x학기를 Controller에 인자로 넘기며 detail.jsp가 불린다.

3. detail.jsp : 학기별 이수 학점 상세 조회. 해당 학기에 들었던 모든 과목을 나열한다.

4. queryCoursesByClassify.jsp : 이수 구분별 학점 조회. 모든 과목에 대한 이수구분을 기준으로 이수학점을 구하여 나열.

5. getRequestableCoursesForm.jsp : 수강 신청 가능 목록을 보여준다. 링크를 누르면
'다음 학기에 개설되는 강의 테이블' 에서 '현재 자신이 수강 신청한 강의 테이블'을 제외하고 보여준다.

6. alreadyListened.jsp : 이미 수강한 과목을 수강신청 했을 때. 돌아가기 버튼을 누르면 다시 수강 신청 가능 목록을 보여준다.

7. getRequestedCourses.jsp : 수강신청에 성공한 목록을 보여준다.

<Controller>
1. HomeController.java : 
* showHome() - home.jsp로 포워딩, RequestMapping("/")

2. CoursesController.java : 현재까지 수강한 과목의 조회 담당.
Class Level RequestMapping("/Course").
CoursesService 객체를 @Autowired로 setter()를 통해 Dependency Injection 받는다.

* public String queryCoursesBySemester(Model model) - 학기별 조회
Method Level RequestMapping("/queryCoursesBySemester"),
queryCoursesBySemester.jsp를 호출

* queryCoursesBySemesterDetail(Model model, int year, int semester) - year, semester에 해당하는 학기별 상세조회
Method Level RequestMapping("/queryCoursesBySemester/detail"),
detail.jsp를 호출

* public String queryCoursesByClassify(Model model) - 이수구분별 조회, Method Level RequestMapping("/queryCoursesByClassify")
queryCoursesByClassify.jsp 호출

3. RequestController.java : 수강신청 및 조회 담당.
Class Level RequestMapping("/Request")
CoursesService 객체를 @Autowired로 setter()를 통해 Dependency Injection 받는다.

*public String getRequestableCourses(Model model) - 수강 신청 가능 목록.
Method Level RequestMapping("/getRequestableCourses")
getRequestableCoursesForm.jsp 호출

*public String doRequestCourse(Model model, String courseID) - 해당 과목 코드에 해당하는 과목을 수강신청.
Method Level RequestMapping("/doRequestCourse")
이미 들었던 강의라면 alreadyListened.jsp
듣지 않았던 강의라면 수강신청 후 getRequestableCoursesForm.jsp를 호출하여 다시 목록을 갱신

*public String getRequestedCourses(Model model) - 수강신청 내역 조회.
Method Level RequestMapping("/getRequestedCourses")
getRequestedCourses.jsp 호출

*public String doDeleteRequestedCourse(Model model, String CourseID) - 해당 과목 코드에 해당하는 과목의 수강신청을 취소
Method Level RequestMapping("/doDeleteRequestedCourse")
getRequestedCourses.jsp 호출하여 다시 목록 갱신

<Service>
1. CoursesService.java : 과목에 관련된 서비스 수행
CourseDAO 객체를 @Autowired를 통해 Dependency Injection 받는다.

*public List<SemesterList> getCoursesBySemester() - xxxx학년도, x학기 별 조회 실시하여 리스트를 반환
*private List<SemesterList> getSemestersLists() - 수강한 과목들 중에서 수강했던 과목들의 xxxx학년도와 x학기를 얻어서 반환
*public List<Course> getCoursesBySemesterDetail(int year, int semester) - year 학년도의 semester학기에 들었던 과목들을 반환
*public int[] getTotalGradeByClassify(List<String> classifies) - 이수구분별 조회에서 이수 구분의 총합을 구하여 배열로 리턴
*public List<String> getClassifiesLists() - 들었던 강좌들의 이수 구분(전지, 일교 등)을 구하여 리턴.
*public List<Course> getRequestableCourses() - 수강신청한 과목들을 리턴
*public boolean isListenedCourse(String courseID) - 해당 과목코드의 과목을 들었는지 안들었는지 리턴
*public void doRequestCourse(String courseID) - 해당 과목코드의 과목 수강신청 수행
*public List<Course> getRequestedCourses() - 수강신청 목록 반환
*public boolean doDeleteRequestedCourse(String CourseID) - 해당 과목코드 수강신청 취소

<Dao>
1. CourseDao.java : 
DataSource 객체를 @Autowired를 통해 Dependency Injection 받고, 이는 JdbcTemplate 객체 생성 시 인자로 쓰인다.
* public List<SemesterList> getSemesterList() : "SELECT distinct Year, Semester FROM course order by Year, Semester"
-> 수강했던 목록에서 학년도와 학기를 중복없이 오름차순으로 쿼리하여 SemesterList 타입으로 매핑하여 반환
* public int getSumBySemester(int year, int semester) : "SELECT sum(CourseGrade) from course where Year=? and Semester=?"
-> Year, Semester에 해당하는 과목들의 이수학점의 총합을 구하여 리턴
* public List<String> getClassifiesLists() : "SELECT distinct Classify from course"
-> 수강했던 목록에서 이수구분을 중복없이 쿼리하여 리턴
* public int getTotalGradeByClassify(String classify) : "SELECT sum(CourseGrade) from course where Classify=?"
-> 수강했던 목록에서 이수구분이 해당되는 모든 레코드의 이수 총합을 구하여 리턴
* public List<Course> getCourses(int year, int semester) : "select * from course where year=? and semester=?"
-> 학년도, 학기에 들었던 Course 객체들을 리턴
* public Course getCourse(String courseID) : "select * from course where CourseID=?"
-> 해당 과목을 들었던 과목 중에서 찾아서 그 객체를 리턴
* public List<Course> getRequestableCourses() : "select * from requestablecourses where CourseID not in (select CourseID from requestedcourses)"
-> '다음 학기에 들을 수 있는 과목 리스트' 중에서 '자신이 수강신청한 과목 리스트'를 제외한 Course 객체들을 리턴
* public boolean doRequestCourse(Course course) : "insert into requestedcourses (CourseID, Year, Semester, CourseName, Classify, CourseGrade) values (?,?,?,?,?,?)"
-> 실제 수강신청 로직
* public List<Course> getRequestedCourses() : "select * from requestedcourses"
-> 수강 신청 내역 전체 조회
* public Course getRequestedCourse(String courseID) : "select * from requestedcourses where CourseID=?"
-> 특정 과목의 수강 신청 내역 조회
* public boolean doDeleteRequestedCourse(String courseID) : "delete from requestedcourses where CourseID=?"
-> 특정 과목 수강 신청 취소
* public Course doRequestCourse(String courseID) : "select * from requestablecourses where CourseID=?"
-> 다음 학기에 개설되는 강좌 테이블에서 특정 과목을 검색

<DB>
1. course : 자신이 수강했던 강좌 테이블
2. requestablecourses : 다음 학기에 개설되는 강좌 테이블
3. requestedcourses : 수강신청한 강좌 테이블