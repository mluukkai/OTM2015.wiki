```java
public class Laskin {
 
    private Lukija lukija;
    private int komentoja;
 
    public Laskin() {
        lukija = new Lukija();
    }
 
    public void kaynnista() {
        while (true) {
            System.out.print("komento: ");
            String komento = lukija.lueMerkkijono();
            if (komento.equals("lopetus")) {
                break;
            }
 
            if (komento.equals("summa")) {
                summa();
            } else if (komento.equals("erotus")) {
                erotus();
            } else if (komento.equals("tulo")) {
                tulo();
            }
        }
        statistiikka();
    }
 
    private void summa() {
        int[] luvut = lueKaksiLukua();
        int tulos = luvut[0] + luvut[1];
        System.out.println("lukujen summa " + tulos);
    }
 
    private void erotus() {
        int[] luvut = lueKaksiLukua();
        int tulos = luvut[0] - luvut[1];
        System.out.println("lukujen erotus " + tulos);
    }
 
    private void tulo() {
        int[] luvut = lueKaksiLukua();
        int tulos = luvut[0] * luvut[1];
        System.out.println("lukujen tulo " + tulos);
    }
 
    private int[] lueKaksiLukua() {
        komentoja++;
 
        int[] luvut = new int[2];
        System.out.print("luku1: ");
        luvut[0] = lukija.lueKokonaisluku();
        System.out.print("luku2: ");
        luvut[1] = lukija.lueKokonaisluku();
 
        return luvut;
    }
 
    private void statistiikka() {
        System.out.println("laskuja laskettiin " + komentoja);
    }
}
```

```java
import java.util.Scanner;
 
public class Lukija {
 
    private Scanner lukija;
 
    public Lukija() {
        lukija = new Scanner(System.in);
    }
 
    public String lueMerkkijono() {
        return lukija.nextLine();
    }
 
    public int lueKokonaisluku() {
        return Integer.parseInt(lukija.nextLine());
    }
}
```

```java
public class Paaohjelma {
    public static void main(String[] args) {       
        Laskin laskin = new Laskin();
        laskin.kaynnista();
    }
}
```


