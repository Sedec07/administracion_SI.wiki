primero ponemos el ovalo de inicio en todos los DF.
luego van los requerimientos o entradas.
acciones
condiciones
procesos o procedimientos

programa para leer dos numeros
import java.util.Scanner;
public class Main
{
	public static void main(String[] args) {
	    Scanner scanner = new Scanner(System.in);
		int n1;
		int n2;
		System.out.println("ingrese el primer numero entero");
		n1 = scanner.nextInt();
		System.out.println("ingrese el segundo numero entero");
		n2 = scanner.nextInt();
		
		if( n1> n2){
		    System.out.println("el numero "+n1+" es mayor que: "+n2);
		    
		} else if(n2>n1){
		    System.out.println("el numero "+n2+" es mayor que: "+n1);
		} else{
		    System.out.println("el numero "+n1+" y "+n2+" son iguales");
		}
		
		
	}
}


caja registradora
[Blank diagram.pdf](https://github.com/user-attachments/files/32135749/Blank.diagram.pdf)


