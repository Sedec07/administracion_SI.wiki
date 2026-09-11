import java.util.Scanner;

public class CajeroAutomatico {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        double saldo = 1000;
        boolean vt = false; 
        boolean vp = false; 
        
        do {
            System.out.println("--- INICIO DE TRANSACCIÓN ---");
            System.out.print("Ingrese tarjeta: ");
            String tarjetaInput = scanner.next();
            vt = tarjetaInput.equalsIgnoreCase("si");
            
            System.out.print("Ingrese PIN: ");
            String pinInput = scanner.next();
            vp = pinInput.equals("1234");
            
            if (!(vp && vt)) {
                System.out.println("Tarjeta o PIN incorrectos. Reintentando...\n");
            }
        } while (!(vp && vt));

        System.out.print("Ingrese monto a retirar: ");
        double vm = scanner.nextDouble();

        if (vm <= saldo) {
            System.out.println("Entregar dinero.");
            System.out.println("Retire su dinero.");
            
            System.out.print("¿Desea imprimir recibo? (si/no): ");
            String imprimir = scanner.next();
            
            if (imprimir.equalsIgnoreCase("si")) {
                System.out.println("Imprimiendo recibo...");
            }
        } else {
            System.out.println("Saldo insuficiente.");
        }

        System.out.println("Fin de la operación.");
        scanner.close();
    }
}
<img width="1600" height="1414" alt="image" src="https://github.com/user-attachments/assets/515eb921-7197-49ca-906a-df0a6d6966a7" />
