
import java.util.Scanner;
public class sumofnumber
{
    public static void main(String[] args)
    {
            Scanner sc=new Scanner(System.in);
            System.out.println("enter the value of array");
            int num=sc.nextInt();
            int i=0;
            int temp=0;
            int j=0;
            int [] a =new int [num];

            System.out.println("enter the value");
            for(i=0;i<a.length;i++)
            {
                a[i] =sc.nextInt();
            }
            for(i=0;i<a.length;i++)
            {
                temp = a[i]+ j ;
                j=temp;
            }
            System.out.println("totale="+temp);
    }

}
