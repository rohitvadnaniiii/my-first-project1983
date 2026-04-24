import java.util.*;

public class condition {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int age = sc.nextInt();

        if (age > 18) {
            System.out.println("adult is ready");
        } else {
            System.out.println("not adult is ready");
        }

        sc.close(); // good practice
    }
}
