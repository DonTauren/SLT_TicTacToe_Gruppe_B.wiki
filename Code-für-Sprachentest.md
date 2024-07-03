# Testing Code für Sprachentest aus dem Unterricht:

***
package org.example;

import org.junit.jupiter.api.Test;

import java.util.Locale;

import static org.junit.Assert.assertEquals;
import static org.junit.jupiter.api.Assertions.*;

class GreetingTranslatorTest {

    @Test
    void when_LocaleEnglish_then_greetingHello() {
        // Arrange
        GreetingTranslator greetingTranslator = new GreetingTranslator();
        Locale locale = Locale.ENGLISH;

        // Act
        String greeting = greetingTranslator.getGreetin(locale);

        // Assert
        assertEquals("Hello", greeting);

    }

    @org.junit.jupiter.api.Test
    void when_LocaleGerman_then_greetingHallo() {
        GreetingTranslator greetingTranslator = new GreetingTranslator();
        Locale locale = Locale.GERMAN;

        String greeting = greetingTranslator.getGreetin(locale);

        assertEquals("Hallo", greeting);
    }

    void when_unsupportedLocale_then_illegal_argument_exception() {
        GreetingTranslator greetingTranslator = new GreetingTranslator();

        assertThrows(IllegalArgumentException.class, () -> greetingTranslator.getGreetin(Locale.FRENCH));
    }
}
Beispielcode aus dem Unterricht für einen test für sprachenübersetzung
package org.example;

import java.util.Locale;

public class GreetingTranslator {

    public String getGreetin(Locale locale) {
        if (Locale.ENGLISH == locale) {
            return "Hello";
        }

        if (Locale.GERMAN == locale) {
            return "Hallo";
        }

        throw new IllegalArgumentException(
                "Language is not supported: " + locale.getLanguage()
        );
    }
}