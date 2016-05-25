 bien static dung de su dung cho cac doi tuong su dung chung nhat , bien static dup bo nho su dung hieu qua hon

```JAVA 


public class demo {

	  int rollno;  
	   String name;  
	   static String college ="BachKhoa";  
	   demo(int r,String n){  
		   rollno = r;  
		   name = n;  
		   }
	   
	   void display (){System.out.println(rollno+" "+name+" "+college);}  
	
	public static void main(String[] args) {
		demo s1 = new demo(111,"Hoang");  
		demo s2 = new demo(222,"Thanh");  
		   
		 s1.display();  
		 s2.display();  
	}
}

```