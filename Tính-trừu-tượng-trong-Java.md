# Tính trừu tượng trong java 
## Trừu tượng (Abstraction)
<p> trừu tượng tức là sự khái quát hóa trong tư duy</p>
<p> rong Java, chúng là sử dụng lớp abstract và abstract interface để có tính trừu tượng.
nói nom  na tức là các phương thức trừu tượng là nuhxng phương thức bạo hàm sử dụng chung.
</p>
### Lớp Abstract trong Java
<p>
Sử dụng từ khóa abstract để khai báo một lớp abstract. Từ khóa này xuất hiện trước từ khóa class trong khai báo lớp.</p>
<p>Một lớp trừu tượng là một lớp mà không được khởi tạo.</p>
```JAVA 
package defaultA;



abstract class Employee
{
   private String name;
   private String address;
   private int number;
   // cunstruster
   public Employee(String name, String address, int number)
   {
	   // hàm dựn
      System.out.println("Xay dung mot Employee");
      this.name = name;
      this.address = address;
      this.number = number;
   }
   // một phương thức double 
   public double computePay()
   {
     System.out.println("Ben trong Employee computePay");
     return 0.0;
   }
   
   public void mailCheck()
   {
      System.out.println("Gui mail kiem tra toi " + this.name
       + " " + this.address);
   }
   public String toString()
   {
      return name + " " + address + " " + number;
   }
   public String getName()
   {
      return name;
   }
   public String getAddress()
   {
      return address;
   }
   public void setAddress(String newAddress)
   {
      address = newAddress;
   }
   public int getNumber()
   {
     return number;
   }
}



public class demo{  
public static void main(String args[]){  
	/* Phan sau la khong duoc phep va se tao mot error */
	 	
    Employee e = new Employee("George W.", "Houston, TX", 43);

    System.out.println("\n Goi mailCheck boi su dung tham chieu Employee --");
    e.mailCheck();
	
}
}  
// khi khoiwr taoj nos xe thong bao loi

```
## Kế thừa lớp Abstract trong Java


