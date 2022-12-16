# JAVA와 ORACLE을 이용한 게시판 프로그램
기능 : 기본적인 CRUD기능 구현
- 게시판 조회
- 게시글 추가
- 게시글 삭제 
- 게시글 수정
- 게시판 비우기

## 다이어그램
**클래스 다이어그램**

![image](https://user-images.githubusercontent.com/97210509/208009149-6642351e-8ea7-4139-9ad5-870ca5c511c6.png)

**시퀀스 다이어그램**

![image](https://user-images.githubusercontent.com/97210509/208009675-9bc8b18c-ac6c-45f3-a5a2-f07d4fa4a918.png)

**유스케이스 다이어그램**

![image](https://user-images.githubusercontent.com/97210509/208010799-ecc81b48-7e39-4924-b18b-71482c259872.png)


## 코드 분석

### Board.java
`package ch20.oracle.sec12;

import java.util.Date;

import lombok.Data;

@Data
public class Board {

	private int bno;
	private String btitle;
	private String bcontent;
	private String bwriter;
	private Date bdate;
	
	
	
}`
게시판의 변수들인 게시물번호, 게시글 제목, 게시글 내용, 작성자, 작성날짜를 담고
Getter와 Setter를 람복을 통해 불러옴
(람복 실행을 위해서는 라이브러리에 lambok.jar 필요함)
게시물 번호 , bno : int
게시물 제목, btitle : String
게시물 내용, bcontet:String
작성자 이름 , bwriter: String
날짜, bdate:Date

![캡처](https://user-images.githubusercontent.com/97210509/208039248-88d4dd86-4737-44f3-91ce-70b607842400.PNG)

***
### Main.java
`public class Main {
	// Field
	private Scanner scanner = new Scanner(System.in);
	private Connection conn;

	// Constructor
	public Main() {
		try {
			Class.forName("oracle.jdbc.OracleDriver");
			conn = DriverManager.getConnection("jdbc:oracle:thin:@localhost:1521/xe", "java", "1234");
		} catch (Exception e) {
			e.printStackTrace();
			exit();
		}
	}`

스캐너와 OracleDB와 연결할 Connection conn을 생성

Main()생성자를 통해, Oracle과 연결


이때, 오라클 드라이버 ojdbc를 설치를 해야함


***
### Main.java -list()
`public void list() {
		//타이틀 및 컬럼명 출력
		System.out.println();
		System.out.println("[게시물 목록]");
		System.out.println("-----------------------------------------------------------------------");
		System.out.printf("%-6s%-12s%-16s%-40s\n", "no", "writer", "date", "title");
		System.out.println("-----------------------------------------------------------------------");
		
		//boards 테이블에서 게시물 정보를 가져와서 출력하기
		try {
			String sql = "" +
				"SELECT bno, btitle, bcontent, bwriter, bdate " +
				"FROM boards " + 
				"ORDER BY bno DESC";
			PreparedStatement pstmt = conn.prepareStatement(sql);
			ResultSet rs = pstmt.executeQuery();
			while(rs.next()) {		
				Board board = new Board();
				board.setBno(rs.getInt("bno"));
				board.setBtitle(rs.getString("btitle"));
				board.setBcontent(rs.getString("bcontent"));
				board.setBwriter(rs.getString("bwriter"));
				board.setBdate(rs.getDate("bdate"));
				System.out.printf("%-6s%-12s%-16s%-40s \n", 
						board.getBno(), 
						board.getBwriter(),
						board.getBdate(),
						board.getBtitle());
			}
			rs.close();
			pstmt.close();
		} catch(SQLException e) {
			e.printStackTrace();
			exit();
		}
		
		//메인 메뉴 출력
		mainMenu();
	}
	public void mainMenu() {
		System.out.println();
		System.out.println("-----------------------------------------------------------------------");
		System.out.println("메인 메뉴: 1.Create | 2.Read | 3.Clear | 4.Exit");
		System.out.print("메뉴 선택: ");
		String menuNo = scanner.nextLine();
		System.out.println();

		switch (menuNo) {
		case "1" -> create();
		case "2" -> read();
		case "3" -> clear();
		case "4" -> exit();
		}
	}
`
게시물 목록을 불러옴

쿼리문을 String으로 입력 후, 실행시킴

Board의 bno, btitle, bcontetn, bwriter, bdate를 통해 가져옴, 
에러발생시, 프로그램 종료


![008](https://user-images.githubusercontent.com/97210509/208011018-71e9040c-8248-4ed2-8e69-84f220ec99cb.png)

![009](https://user-images.githubusercontent.com/97210509/208011022-25501edb-5955-4718-b150-356c20a089af.png)

![010](https://user-images.githubusercontent.com/97210509/208011023-687c0a72-427c-4d2c-8efc-2f4494bf2c01.png)

![011](https://user-images.githubusercontent.com/97210509/208011026-114872bd-a62c-496a-9f80-bd1b30b1edb1.png)

![012](https://user-images.githubusercontent.com/97210509/208011030-280a74d5-2ebb-4b65-9602-617436193a4a.png)

![013](https://user-images.githubusercontent.com/97210509/208011031-82ec4964-671c-4f2f-9836-e02fe5b0b1ac.png)

![014](https://user-images.githubusercontent.com/97210509/208011032-e26cdfab-3232-48fa-82e1-3024a4c51803.png)

![015](https://user-images.githubusercontent.com/97210509/208011034-36ede39c-84d2-4017-90ef-f7034e0d6d4a.png)

