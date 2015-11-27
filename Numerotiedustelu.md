Luokkaan henkilö lisättiin seuraavat annotaatiot:
```java
@Entity
public class Henkilo implements Comparable<Henkilo> {
    @Id ObjectId id;
    private String nimi;
    @Embedded
    private List<String> puhelinnumerot;
    @Embedded
    private Osoite osoite;
}
```

Kaikki muut muutokset kohdistuivat luokkaan <code>NumeroJaOsoitePalvelu</code>:

```java
package numerotiedustelu;
 
import com.mongodb.MongoClient;
import java.util.*;
import org.mongodb.morphia.Datastore;
import org.mongodb.morphia.Morphia;
import org.mongodb.morphia.query.Query;
 
public class NumeroJaOsoitePalvelu {
    private Datastore store;
    
    public NumeroJaOsoitePalvelu() {
        Morphia morphia = new Morphia();
        MongoClient mc = new MongoClient("80.69.172.211:27017");
        store = morphia.createDatastore(mc, "otm6");        
    }
 
    private Query<Henkilo> henkilot(){
        return store.createQuery(Henkilo.class);
    }
    
    public void lisaaNumero(String nimi, String numero) {
        Henkilo h = haeTaiLuoJosEiOlemassa(nimi);
        
        h.lisaaPuhelinnumero(numero);
        store.save(h);
    }
 
    public Collection<String> haeNumerot(String nimi) {
        Henkilo h = haeNimenPerusteella(nimi);
        if ( h==null ) {
            return new ArrayList<>();
        }        
        
        return h.getPuhelinnumerot();
    }
 
    public String haeNimi(String numero) {
        Henkilo h = henkilot().field("puhelinnumerot").equal(numero).get();
        if ( h==null ) {
            return "";
        }          
        return h.getNimi();
    }
 
    public void lisaaOsoite(String nimi, String katu, String kaupunki) {
        Henkilo h = haeTaiLuoJosEiOlemassa(nimi);
        
        h.setOsoite(new Osoite(katu, kaupunki));
        System.out.println("");
        store.save(h);
    }
    
    public Henkilo haeNimenPerusteella(String nimi) {
        return henkilot().field("nimi").equal(nimi).get();
    }
 
    public void poista(String nimi) {
        Henkilo h = haeNimenPerusteella(nimi);
        store.delete(h);
    }

    private Henkilo haeTaiLuoJosEiOlemassa(String nimi) {
        Henkilo h = haeNimenPerusteella(nimi);
        if ( h!=null ) {
            return h;
        }
        return new Henkilo(nimi);
    }    
}
```

