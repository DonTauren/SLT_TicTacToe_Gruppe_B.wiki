# Welcome to the SLT_TicTacToe_Gruppe_B wiki!

##  What we have to do:
### Dokumentation:
* Screenshots und Beschreibung wie wir das repository in github initialisieren
* new branches für jede user story und alle workflow tests (z.B. feature/pom.xml; für die pom.xml datei mit checkstyle, junit.jupiter und surefire)
* pull die user stories durch das kanban board
  * Beschreibe was man macht, nachdem man eine User story zugewiesen bekommt
  * eine Beispielhafte reicht

***

### Git:
* branch namen richtig zuweisen
  * git branch feature/_hier die jeweilige Benennung einfügen_
* commit und commit messages richtig machen
  * git commit -m "_Hier die richtige message einfügen_"

***

### Testing:
* jede Methode braucht 2 unit tests
* tests müssen automatisch bei jedem feature branch push ausgeführt werden
  * Beispielhafter Sprachentest aus dem Unterricht: 
`package org.example;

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
}`

***
### Building:
* Es muss eine ausführbare .jar Datei erstellt werden, wenn die feature branches pull merged werden



