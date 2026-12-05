# Java-Program-2
Practice program
import java.util.Scanner;

public class StringExtract {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);

System.out.print("Enter a string: ");  
    String text = sc.nextLine();  

    System.out.print("Enter starting index: ");  
    int start = sc.nextInt();  

    System.out.print("Enter ending index: ");  
    int end = sc.nextInt();  

    if (start >= 0 && end <= text.length() && start <= end) {  
        String result = text.substring(start, end);  
        System.out.println("Extracted string: " + result);  
    } else {  
        System.out.println("Invalid index range.");  
    }  
    sc.close();  
}

}

Output :

Enter a string: Computer Science
Enter starting index: 0
Enter ending index: 8
Extracted string: Computer
