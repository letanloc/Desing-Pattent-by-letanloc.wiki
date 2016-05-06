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
<p>
 Kết quả in ra sẽ là:
</p>
```JAVA 
gia tri a 1000
gia tri b 1233


```