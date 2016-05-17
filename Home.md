<palign="center">
Design Pattent
</p>
> 
<p>
## Kế thừa 
<br/>
 Kế thừa trong Java tức là khi một lớp a kế thừa một lớp b chúng ta có thể truy vấn thuộc tính của lớp b  thong qua lớp a.
<p>
<p>vide </p>
```JAVA 
 class Employee{
    public int Salary =1000;
}
class  Programer{
    public int   pro = 1233;
}
 class main{
	public static void main(String[] args) {
		Programer  proramnet = new Programer();
	       System.out.print("gia tri a "+ proramnet.Salary);
               System.out.print("gia tri b " +proramnet.pro) );
	}
}
 ```
```JAVA 
gia tri a 1000
gia tri b 1233
```
<p> Đa kế thừa không được sử dụng trong Java để giảm tính phức tạp.
 </p>
<p>vi du </p>

```JAVA

class A{  
void msg(){System.out.println("Hello");}  
}  
class B{  
void msg(){System.out.println("Welcome");}  
}  
class C extends A,B
{ //gia su neu no da co  
   
 Public Static void main(String args[]){  
   C obj=new C();  
   obj.msg();//Bay gio phuong thuc msg() nao se duoc goi?  
}  
}  
```
<p> 
  khi đa kế thừa nhiều lớp khác nhau vd ở trên la kê thừa a và b và a,b có hai hàm trùng nhau  thì main chạy sẽ            không hiểu là thằng nào, java đã hạn chế vấn đề đấy.
</p>
### implements  
<p> dùng đễ kế thừa các lớp interface  : interface là một class chị chứa các  method(hàm) abstract và các  biến final   khi một class implement một interface thi  thì nó phải  thêm vào các method từ inteface và thực hiện thêm override các hàm đó, một interface có thể đươc kế thừa từ nhiều lớp khác nhau, một class có thể có nhiều interface khác nhau.
 </p>
<p>
 Khi sử dụng các hàm  có giá trị sử dụng chung cho nhiều class khác nhau theo tôi thì nên  thực hiện tạo các hàm sự dụng chung cho nó 
</p>
```JAVA 

package Model;

public interface PhepTinh {

		void  Cong(int a , int b);
		void  Tru (int a, int b);
		 
}




package designPatten;

import Model.PhepTinh;

public class Tinhtoan  implements PhepTinh{

	
	@Override
	public void Cong(int a, int b) {
		// TODO Auto-generated method stub
		
		System.out.println((a+b)+"");
	}

	@Override
	public void Tru(int a, int b) {
		// TODO Auto-generated method stub
		System.out.println((a-b)+"");
	} 

}
```
## instanceof
<p>
instanceof đùng để kiểm tra kiểu dữ liệu   của nó 
ví dụ a exstent  b 
khi a instanceof b  thì nó sẽ xem thử a có phải là b hay không.
</p>
#Tính đa hình trong java 
<p> Có hai kiểu đa hình trong Java: Đa hình tại compile time và đa hình runtime.</p>
### Upcasting trong java
```JAVA  
 class a{} 
class b extents a{}
a =new b();// cái này được gọi là một upcasting 
```
<p>
 theo tôi hiểu upcasting tức là một class b kết thùa class a và khi gọi class a ra có thể   từ class b vì b dã kế thừa a nên chứa tâts cả các giá trị của a
</p>
#### tham chiếu.
<p>  tức là một class a dã có phương thức đó  class b kế thưa class a nhưng vẩn có phương thức đó của riêng lớp b cái đó gọi là  ghi đè 
 </p>
### vis dụ về môt upcasting ghi đè.
```JAVA 

package defaultA;
public class demo {
	public static void main(String[] args) {		 
			a  as =new b(); // đây là một upcasting 
		 	as.run();
	}
}

class  a {
	
void run(){
	System.out.print("day là class a ");
}	
}
class b extends a{
	void run(){
		System.out.print("day la class b");
	}
		
}
 // gía trị trả về sẽ là run class b đây là tính da hình runtime 
// nó khồn được quết định bởi trinh biên dich
// jvm  nó là tạo ra môi trường máy ảo để thực thi mã java bytecode.
///Khi việc gọi phương thức được quyết định bởi JVM chứ không phải Compiler, vì thế đó là đa hình tại runtime.
```
### ví du về tính đa hình thât trong Java
```JAVA 

package defaultA;
//public class demo {
//	public static void main(String[] args) {		 
//			
//	}
//}
// một ví dụ thực tế về tinhs da hinh runtime trong java

class Bank{  
int getRateOfInterest(){return 0;}  
}  
  
class VCB extends Bank{  
int getRateOfInterest(){return 8;}  
}  
  
class AGR extends Bank{  
int getRateOfInterest(){return 7;}  
}  
class CTG extends Bank{  
int getRateOfInterest(){return 9;}  
}  
  
public class demo{  
public static void main(String args[]){  
Bank b1=new VCB();  
Bank b2=new AGR();  
Bank b3=new CTG();  
System.out.println("VCB lai suat la: "+b1.getRateOfInterest());  
System.out.println("AGR lai suat la: "+b2.getRateOfInterest());  
System.out.println("CTG lai suat la: "+b3.getRateOfInterest());  
}  
}  


```
<p> chúng ta có thể thực hiện một hành động đơn theo nhiều cách khác nhau gọi là tính đa hình. bắng cách nạp chồng và ghi đè </p>
<p> đa hinhd trong java không thể có bởi 1 thuộc tính dữ liệu </p>
<p> ví dụ</p>
```JAVA 
package defaultA;
class a{
	 int thuoctinh =10;
}
 class  b extends a{
	 int thuoctinh = 20;
 }

public class demo{  
public static void main(String args[]){  
	a  ss =new b();
	// nó sễ in ra a
	System.out.println(ss.thuoctinh);
}
}  
```


