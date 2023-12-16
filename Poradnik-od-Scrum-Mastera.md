## Workflow

Tutaj mini instrukcja jak posługiwać się systemem kontroli wesji i issue trackerem (git i GitHub) oraz jak dodawać kod do projektu.

### Oznaczenie siebie jako osoby odpowiedzialnej za zmiany

Część projektu, którą chce się robić należy zaassignować na siebie. Po zrobieniu tego należy utworzyć brancha w systemie git, który będzie odzwierciedlał nazwą dodawaną funkcjonalność np. dla milestone "Rozwijanie skrótów" utworzenie brancha powinno wyglądać w ten sposób `git checkout -b expanding-shortcuts`. Issuesy najlepiej przypisywać na siebie według Milestone'ów i tworzyć jeden branch na pracę z issuesów. Nie powinno się niczego commitować na main'a - ten branch służy jako punkt wyjścia dla wszystkich innych i zmiany powinny się na nim pojawiać jedynie po merge requestach (na githubie chyba to się nazywa pull request).

### Przekazanie zmian do weryfikacji

Po utworzeniu brancha można zacząć pracę nad zmianami -> po utworzeniu zmian z wykonywanego issue'sa powinno się dodać commit'a z nazwą opisującą dodane zmiany np. `git commit -m "Add documentation"`. Dodawane zmiany powinny przechodzić w systemie automatycznego budowania (ptaszek lub iks przy nazwie commita na githubie).

Po ukończeniu pracy nad wybranymi issuesami należy otworzyć Merge request z brancha z pracą do main'a oraz przypisać inną osobę do review (zarówno na issues'ach jak i na merge requescie). Osoba przypisana do review odpowiedzialna będzie za zweryfikowanie zmian oraz wykonanie merge'a brancha. Reviewer po zmergowaniu zmian zamyka issue'sa. 

## Dodawanie nowych rzeczy w kodzie

Ogólnie to sprawa wygląda tak, że nasz Project Manager wymaga żebyśmy użyli czegoś takiego jak Decorator Pattern. Oznacza to mniej więcej tyle, że powinniśmy się trzymać schematu -> jedno polecenie transformujące np. upper -> jedna klasa np. UppercaseDecorator. Tutaj daję przykład jak taką zrobić:

``` java
package pl.put.poznan.transformer.logic;

// klasa powinna rozszerzać podstawowy transformer, który zwarca dokładnie to samo, czym jest nakarmiony
public class UppercaseDecorator extends BasicTextTransformer {
    // tu zmienna z wcześniej wykorzystywanym transformerem
    private final TextTransformer transformer;

    // konstruktor który przypisuje podany transformer to zmiennej wyżej
    public UppercaseDecorator(TextTransformer wrappedTransformer) {
        transformer = wrappedTransformer;
    }

    // nadpisanie metody transform która zawsze przyjmuje String'a z textem i zwraca też Stringa
    // w zwracajnej zmiennej powinna zostać najpierw wywołana zmiana z dekorowanego transformersa (pole transformer), a następnie dokonana 
    // zostaje transformacja charakterystyczna dla tego transformersa (tutaj zmianna na uppercase).
    @Override
    public String transform(String text) {
        return transformer.transform(text).toUpperCase();
    }
}
```

Każda klasa dekorująca powinna być w osobnym pliku z nazwą odpowiadającą nazwie klasy.

### Dołączanie swojego transformatora do kompletu

Za łączenie transformerów odpowiada klasa TextTransformerBuilder. Aby dodać swój transformer należy jedynie zmodyfikować switcha, by obsługiwał nowe polecenie.

``` java
package pl.put.poznan.transformer.logic;

import java.util.ArrayList

public class TextTransformerBuilder {
    private final ArrayList<String> transformations;

    public TextTransformerBuilder() {
        this.transformations = new ArrayList<>();
    }

    public TextTransformerBuilder(ArrayList<String> transformations) {
        this.transformations = transformations;
    }

    public void addTransformation(String transformationCommand) {
        transformations.add(transformationCommand);
    }

    public TextTransformer getTransformer() {
        TextTransformer textTransformer = new TransformerDecorator(new BasicTextTransformer());
        for (var transform : transformations) {
            switch (transform) {
                case "upper":
                    textTransformer = new UppercaseDecorator(textTransformer);
                    break;
                case "lower":
                    textTransformer = new LowercaseDecorator(textTransformer);
                    break;
                case "capitalize":
                    textTransformer = new CapitalizeDecorator(textTransformer);
                    break;
            }
        }
        return textTransformer;
    }

```

### Testowanie transformera

Testy tranformera powinny obejmować przypadek bazowy (podanie pustego stringa), kilka prostych przypadków i jeden bardziej złożony. Może to wyglądać na przykład tak:
``` java
package pl.put.poznan.transformer.logic;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class CapitalizeDecoratorTest {
    private TextTransformer transformer;

    @BeforeEach
    void setUp() {
        TextTransformerBuilder builder = new TextTransformerBuilder();
        builder.addTransformation("capitalize");
        transformer = builder.getTransformer();
    }

    @Test
    void testDecorateCapitalizeAllLower() {
        String got = transformer.transform("cheetah");

        assertEquals("Cheetah", got);
    }

    @Test
    void testDecorateCapitalizeWithSpaces() {
        String got = transformer.transform("a b c d e f g");

        assertEquals("A B C D E F G", got);
    }

    @Test
    void testDecorateCapitalizeEmptyString() {
        String got = transformer.transform("");

        assertEquals("", got);
    }

    @Test
    void testDecorateCapitalizeSingleWord() {
        String got = transformer.transform("apple");

        assertEquals("Apple", got);
    }

    @Test
    void testDecorateCapitalizeSingleLetter() {
        String got = transformer.transform("a");

        assertEquals("A", got);
    }

    @Test
    void testDecorateCapitalizeComplexSentence() {
        String sentence = "this is a complex sentence with multiple words and punctuation!";
        String expected = "This Is A Complex Sentence With Multiple Words And Punctuation!";

        String got = transformer.transform(sentence);

        assertEquals(expected, got);
    }
}
```

### Dokumentacja

Każda klasa powinna zostać sowicie okraszona dokumentacją typu javadoc. Jest to wymaganie od naszego PM'a, nie da się tego uniknąć.
Tutaj przykład dokumentacji klasy
``` java
package pl.put.poznan.transformer.logic;

import java.util.ArrayList;

/**
 * TextTransformerBuilder is a class that builds a TextTransformer object.
 * It is used to create a TextTransformer object with a specific set of decorators.
 * It allows adding transformations to build TextTransformer object.
 * Once all transformations are added, getTransformer() method returns a TextTransformer object.
 * Class can be also constructed with a list of transformations to be added.
 */
public class TextTransformerBuilder {
    /**
     * List of transformations to be added to the TextTransformer object.
     */
    private final ArrayList<String> transformations;

    /**
     * Default constructor.
     * Initializes transformations list.
     */
    public TextTransformerBuilder() {
        this.transformations = new ArrayList<>();
    }

    /**
     * Constructor with a list of transformations to be added.
     * @param transformations List of transformations to be added.
     */
    public TextTransformerBuilder(ArrayList<String> transformations) {
        this.transformations = transformations;
    }

    /**
     * Adds a transformation to the list of transformations to be added.
     * @param transformationCommand Transformation to be added.
     */
    public void addTransformation(String transformationCommand) {
        transformations.add(transformationCommand);
    }

    /**
     * Returns a TextTransformer object with all transformations added.
     * All possible transformations should be added to switch-case statement.
     * @return TextTransformer object with all transformations added.
     */
    public TextTransformer getTransformer() {
        TextTransformer textTransformer = new TransformerDecorator(new BasicTextTransformer());
        for (var transform : transformations) {
            switch (transform) {
                case "upper":
                    textTransformer = new UppercaseDecorator(textTransformer);
                    break;
                case "lower":
                    textTransformer = new LowercaseDecorator(textTransformer);
                    break;
                case "capitalize":
                    textTransformer = new CapitalizeDecorator(textTransformer);
                    break;
            }
        }
        return textTransformer;
    }
}
```