```java
public class JoukkueTest {

    private Joukkue joukkue;

    @Before
    public void setUp() {
        joukkue = new Joukkue("testiJoukkue");
    }

    @Test
    public void tyhjanJoukkueenKokoOnNolla() {
        assertEquals(0, joukkue.koko());
    }

    @Test
    public void kokoToimii() {
        joukkue.lisaaPelaaja(new Pelaaja("testiPelaaja"));
        assertEquals(1, joukkue.koko());
    }
  
    @Test
    public void kokoToimiiMonella() {
        joukkue.lisaaPelaaja(new Pelaaja("testiPelaaja"));
        joukkue.lisaaPelaaja(new Pelaaja("testiPelaaja"));
        joukkue.lisaaPelaaja(new Pelaaja("testiPelaaja"));
        assertEquals(3, joukkue.koko());
    }

    @Test
    public void maksimiKokoToimii() {
        for (int i = 0; i < 10; i++) {
            joukkue.lisaaPelaaja(new Pelaaja("testiPelaaja"));
        }
        assertEquals(5, joukkue.koko());
        
        joukkue.asetaMaksimikoko(7);
        for (int i = 0; i < 10; i++) {
            joukkue.lisaaPelaaja(new Pelaaja("testiPelaaja"));
        }
        assertEquals(7, joukkue.koko());

    }
  
    @Test
    public void pelaajatMerkkijonolistanaToimii() {
        joukkue.lisaaPelaaja(new Pelaaja("matti"));
        joukkue.lisaaPelaaja(new Pelaaja("teppo", 1));

        ArrayList<String> odotettuTulos = new ArrayList<>();
        odotettuTulos.add("matti, maaleja 0");
        odotettuTulos.add("teppo, maaleja 1");
        
        assertEquals(odotettuTulos, joukkue.pelaajatMerkkijonolistana());
    }

    @Test
    public void maalitToimiiYhdellaPelaajalla() {
        joukkue.lisaaPelaaja(new Pelaaja("testipelaaja", 5));
        assertEquals(5, joukkue.maalit());
    }

    @Test
    public void maalitToimiiMonellaPelaajalla() {
        joukkue.lisaaPelaaja(new Pelaaja("testipelaaja", 4));
        joukkue.lisaaPelaaja(new Pelaaja("testipelaaja", 3));
        joukkue.lisaaPelaaja(new Pelaaja("testipelaaja", 2));
        joukkue.lisaaPelaaja(new Pelaaja("testipelaaja", 1));
        assertEquals(10, joukkue.maalit());
    }

}
```