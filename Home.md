Welcome to the javaCrawlingUsingJSoup wiki!

CrawlingTest.java
package main;

import java.awt.AWTException;
import java.awt.Robot;
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.nodes.Element;
import org.jsoup.select.Elements;

public class CrawlingTest {
	
	public static void main(String[] args) {
		
		BufferedWriter bw = null;
		
		/* 1. 파일을 생성 */
		try{
			bw = new BufferedWriter(new FileWriter("겟 아웃 영화 평.txt"));
		} catch(IOException e){
			e.printStackTrace();
		}
		
		/* 2. 페이지에서 가져옴 */
		Document doc; // jsoup document
		Elements contents; // jsoup contents
		int page = 1; // 페이지 번호
		long start = System.currentTimeMillis();
		for(page=1; page<=16000; page++){
			try {
				Robot rb = new Robot();
				rb.delay(500);
			} catch (AWTException e1) {
				// TODO Auto-generated catch block
				e1.printStackTrace();
			}
			
			System.out.println(page);
			try{
//				doc = Jsoup.connect("http://movie.naver.com/movie/bi/mi/pointWriteFormList.nhn"
//						+ "?code=156083&type=after&isActualPointWriteExecute=false&isMileageSubscriptionAlready=false"
//						+ "&isMileageSubscriptionReject=false&page=1" + page).get();
//				contents = doc.select(".score_reple>p");
				doc = Jsoup.connect("http://movie.naver.com/movie/bi/mi/pointWriteFormList.nhn"
						+ "?code=156083&type=after&isActualPointWriteExecute=false&isMileageSubscriptionAlready=false"
						+ "&isMileageSubscriptionReject=false&page=1" + page).get();
				contents = doc.select(".score_reple>p");
				
				// element 정보 추출
				for(Element content : contents){
					bw.write(content.text());
					bw.newLine();
					bw.flush();
				}
			} catch(IOException e){
				e.printStackTrace();
				page--;
			}
		}
		try{
			bw.close();
		} catch(IOException e){
			e.printStackTrace();
		}
		long end = System.currentTimeMillis();
		System.out.println("경과시간 : " + (end-start)/1000.0);
		

	}

}
