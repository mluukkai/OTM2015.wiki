```java
public class LaskinTest extends AssertJSwingJUnitTestCase {
    FrameFixture window;
    
    @Test
    public void tulosAlussaNolla() {
        assertTulos(0);    
    }    

    @Test
    public void luvunLisaysNolaanToimii() {
        lisaa(10);
        assertTulos(10);    
    }        
    
    @Test
    public void luvunVahennysNollastaToimii() {
        vahenna(10);
        assertTulos(-10);  
    } 

    @Test
    public void monimutkainenLaskuToimii() {
        lisaa(3);
        vahenna(6);
        lisaa(7);
        vahenna(2);
        
        assertTulos(3-6+7-2);
    }     
    
    @Test
    public void epavalidiSyoteKasitellaanOikein() {
        lisaa(10);
        window.textBox("syote").enterText("abc");
        window.button("+").click();        
        assertTulos(10);  
        window.textBox("syote").requireText("");
    } 
    
    @Test
    public void nollausEiKlikattavissaAlussa() {
        window.button("Z").requireDisabled();
    } 

    @Test
    public void nollausKlikattavissaKunTulosEiNolla() {
        lisaa(10);
        window.button("Z").requireEnabled();
    }  
    
    @Test
    public void nollausNollaaTuloksen() {
        lisaa(10);
        window.button("Z").click();
        assertTulos(0);
    }     
    
    @Test
    public void nollausEiKlikattavissaKunTulosNolla() {
        lisaa(10);
        vahenna(7);
        vahenna(3);
        window.button("Z").requireDisabled();
    }     
    
    @Override
    protected void onSetUp() {
        application(Main.class).start();

        window = findFrame(new GenericTypeMatcher<Frame>(Frame.class) {
            protected boolean isMatching(Frame frame) {
                return frame.isShowing();
            }
        }).using(robot());        
    }   

    protected void assertTulos(int tulos) {
        window.textBox("tulos").requireText(""+tulos);
    }
    
    protected void lisaa(int arvo) {
        window.textBox("syote").enterText(""+arvo);
        window.button("+").click();
    }

    protected void vahenna(int arvo) {
        window.textBox("syote").enterText(""+arvo);
        window.button("-").click();
    }     
}

```

```java
public class NumerotiedusteluTest {

    ByteArrayOutputStream tulosvirta;
    String NL = "\n";
      
    @Before
    public void setUp() {
        tulosvirta = new ByteArrayOutputStream();
        System.setOut(new PrintStream(tulosvirta));
    }

    @Test
    public void menuTulostuu() {
	String syote = muodosta("x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();

        String tulos = tulosvirta.toString();
        
        assertTrue(tulos.contains("1 lisää numero"));
        assertTrue(tulos.contains("2 hae numerot"));
        assertTrue(tulos.contains("3 hae puhelinnumeroa vastaava henkilö"));
    }

    @Test
    public void tuntemattomanNumeroaEiLoydy() {
	String syote = muodosta("2","arto","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("ei löytynyt"));
    }    
    
    @Test
    public void josHenkilolleLisattyNumeroSeLoydetaan(){
	String syote = muodosta("1","arto","09-1234","2","arto","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("09-1234"));        
    }
    
    //jos henkilölle on lisätty useita numeroita, löydetään numerot hakuoperaatiolla
    @Test
    public void josHenkilolleLisattyUseitaNumeroitaKaikkiLoydetaan(){
	String syote = muodosta("1","arto","09-1234","1","arto","09-4321","2","arto","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("09-1234") && tulos.contains("09-4321"));        
    }
   

    @Test
    public void numeroaVastaavaHenkiloLoydetaan(){
	String syote = muodosta("1","arto","09-1234","3","09-1234","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("arto"));        
    }
    
    @Test
    public void josNumeroaEiVastaavaaHenkiloaEiLoydyKetaan(){
	String syote = muodosta("1","arto","09-1234","3","09-4321","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("ei löytynyt"));        
    }
    
    @Test
    public void hakuKunOsoiteJaNumeroNakyvatTiedoissa(){
	String syote = muodosta("1","arto","09-1234","4","arto","tapiola","espoo","5","arto","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("tapiola espoo")); 
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("09-1234")); 
    }
    
    @Test
    public void hakuKunEiOsoitetta(){
	String syote = muodosta("1","arto","09-1234","5","arto","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("osoite ei tiedossa")); 
    }
    
    @Test
    public void hakuKunNumeroEiTiedoissa(){
	String syote = muodosta("4","arto","tapiola","espoo","5","arto","x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("ei puhelinta")); 
    }    

    @Test
    public void poistonJalkeenEiTietoja(){
	String syote = muodosta(
                "1","arto", "09-1234",
                "4","arto", "tapiola", "espoo",
                "6","arto",
                "2","arto", 
                "3","09-1234",
                "5","arto",
                "x");
        
	Numerotiedustelu tiedustelu = new Numerotiedustelu(new Scanner(syote));
        tiedustelu.kaynnista();
        
        String tulos = tulosvirta.toString();
        
        assertTrue("ohjelman tulostus oli: "+tulos, tulos.contains("ei löytynyt")); 
        assertFalse("ohjelman tulostus oli: "+tulos, tulos.contains("09-1234"));
        assertFalse("ohjelman tulostus oli: "+tulos, tulos.contains("arto"));
        assertFalse("ohjelman tulostus oli: "+tulos, tulos.contains("tapiola espoo"));
    }    

    private String muodosta(String... lines) {
        String linesWithEnter = "";
        for (String line : lines) {
            linesWithEnter += line + "\n";
        }
        return linesWithEnter;
    }    
}

```