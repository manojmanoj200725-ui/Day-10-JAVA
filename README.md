import java.util.Scanner;
class number
{
public static void main(String[] args)
{
Scanner sc = new Scanner(System.in);
int num;
System.out.println("ENter a number:");
num = sc.nextInt();
if(num%2==0)
{
System.out.println("Even:");
}else{
System.out.println("Odd:");
}
}
}
