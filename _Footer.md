```JAVA 


public class demo {

 static	int count=0; //se lay bo nho (memory) khi bien instance duoc tao  
	 //Ket qua thuc hien chuong trinh hien ra 3 so 1 o 3 dong 
	demo(){  
	count++;  
	System.out.println(count);  
	}  
	  
	public static void main(String args[]){  
	  /*
	   *  tuc la the nay 
	   *  vi co bien satic nen gia tri count chi duoc khoi tao lan dau tien 
	   *  do do khi tao ba lop khac nhau thi chung cung chi co mot 
	   *  count
	   *    goi c1  ra c1 count =0 +1 bang 1
	   *    goi c2 ra vi count da co gia tri  nen ta thuc hien count+1 thanh 2
	   *    
	   * */
		 /*
		  *  truong hop khong  static moi lan tao ra mot count la moi lan  tao moi  chu kho
		  *  phai lap di lap lai
		  * */
		demo c1=new demo();  
		demo c2=new demo();  
		demo c3=new demo();  
	  
	 }  
}


```