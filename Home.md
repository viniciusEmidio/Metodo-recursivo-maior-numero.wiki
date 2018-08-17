Welcome to the Metodo-recursivo-maior-numero wiki!
package exe02;

import java.util.Scanner;

public class Exe02 {

    public static void main(String[] args) {
        Scanner imput = new Scanner(System.in);
        System.out.println("Digite o tamanho do vetor: ");
        int m = imput.nextInt();
        //int indice;
        int[] size = new int[m];
        int i = 0;

        while (size.length > i) {

            System.out.println("Digite os valores do vetor: ");
            size[i] = imput.nextInt();
            i++;

        }
        // indice = i;
        System.out.println("Maior número encontrado no vetor: " + maiorVetor(size, --i));
    }

    public static int maiorVetor(int[] numeros, int posicao) {

        //return numeros[posicao-1];
        if (posicao == 1) {
            return numeros[0];
        } else {
            int maiorNumero = maiorVetor(numeros, posicao - 1);
            if (maiorNumero > numeros[posicao - 1]) {
                return maiorNumero;

            }else{
                return numeros[posicao-1];
            }
        }
    }
}
