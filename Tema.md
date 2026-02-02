import java.util.Scanner;

public class Tema {
    public static void main(String[] args) {

        // ===== Tema 1: Ghiceste Numarul =====
        int secret = 7;
        Scanner scanner = new Scanner(System.in);

        int guess = 0;

        while (guess != secret) {
            System.out.print("Ghiceste numarul: ");
            guess = scanner.nextInt();

            if (guess == secret) {
                System.out.println("Felicitari! Ai ghicit numarul!");
            } else {
                System.out.println("Nu este corect. Incearca din nou.");
            }
        }

    }
}

public class SumaNumerelor {

   public static void main(String[] args) {
        // ===== Tema 2: Suma Numerelor =====
        int suma = 0;

        for (int i = 1; i <= 100; i++) {
            suma += i;
        }

        System.out.println("Suma primelor 100 de numere este: " + suma);
    }
}




