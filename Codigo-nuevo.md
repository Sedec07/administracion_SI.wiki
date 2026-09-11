import java.util.Scanner;

public class CajeroAutomatico {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        double saldo = 1000.0;
        boolean vt = false;
        double vm = 0.0;
        String imprimir = "";
        int pin = 0;

        do {
            System.out.println("Ingrese tarjeta (escriba 'si' para insertar tarjeta):");
            String entradaTarjeta = scanner.next();
            vt = entradaTarjeta.equalsIgnoreCase("si");
            
            if (!vt) {
                System.out.println("Tarjeta no detectada o inválida.\n");
            }
        } while (!vt);

        boolean pinValido = false;
        do {
            System.out.print("Ingrese PIN: ");
            pin = scanner.nextInt();

            if (pin == 0000) { 
                pinValido = true;
            } else {
                System.out.println("PIN no valido\n");
            }
        } while (!pinValido);

        do {
            System.out.print("Ingrese monto a retirar: ");
            vm = scanner.nextDouble();

            if (vm <= saldo) {
                saldo -= vm;
                System.out.println("Entregar dinero");
                System.out.println("Por favor retire su dinero");
                break;
            } else {
                System.out.println("Saldo insuficiente\n");
            }
        } while (true);

        System.out.print("Desea imprimir recibo (si/no): ");
        imprimir = scanner.next();

        if (imprimir.equalsIgnoreCase("si")) {
            System.out.println("Recibo impreso");
        }

        System.out.println("Fin de la operación");
        System.out.println("Fin");

        scanner.close();
    }
}
<img width="789" height="1160" alt="DF cajero Erazo drawio" src="https://github.com/user-attachments/assets/9cf5b141-8399-46d7-b57f-50e9659ff338" />

