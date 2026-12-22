# Rada Mastermind

[English](README.md) · **Polski**

Masz trudną decyzję i widzisz ją tylko z jednej strony. Ta wtyczka do Claude dobiera 3-6 doradców, którzy myślą inaczej niż Ty i inaczej niż reszta składu, i prowadzi rozmowę. Na koniec każdy głosuje, a Ty widzisz, o co się spierają i co jest najważniejsze. Decydujesz Ty.

## Instalacja

**W przeglądarce lub aplikacji Claude:** otwórz [claude.ai/customize/plugins](https://claude.ai/customize/plugins), wybierz **Add > Add marketplace**, wklej `https://github.com/lukaszpa01/rada-mastermind` i dodaj wtyczkę.

**W Claude Code:**

```
/plugin install rada-mastermind --marketplace lukaszpa01/rada-mastermind
```

Starsza wersja Claude Code: `claude plugin marketplace add lukaszpa01/rada-mastermind`, potem `claude plugin install rada-mastermind@rada-mastermind`.

## Trzy przykłady na start

```
/rada-mastermind:mastermind Czy podnieść ceny stałym klientom o 20%?
```

```
/rada-mastermind:mastermind premortem: w marcu otwieram drugi lokal
```

```
/rada-mastermind:mastermind 1 na 1 z Seneką: ciągle brakuje mi czasu
```

Działa też zwykłe zdanie: „potrzebuję spojrzeć na to z kilku stron”.

## Czyje perspektywy modeluje rada

- **21 postaci historycznych**, na przykład Marek Aureliusz, Seneka i Benjamin Franklin.
- **22 archetypy**, na przykład Sceptyk ryzyka, Negocjator kryzysowy i Konstruktor ofert. Większość wzoruje się na publicznym dorobku znanej osoby. Możesz wezwać je jej nazwiskiem, a każda wypowiedź ma podpis „w stylu”.
- **4 role**: adwokat diabła, sceptyczny inwestor, Twój klient, Ty za 10 lat.

Brakuje Ci kogoś? `/rada-mastermind:mentor` zbuduje nowy głos i pokaże go przed zapisem.

## Twoje pliki

- Działa bez konfiguracji. Nic nie zapisuje się bez Twojej zgody.
- Za zgodą zapisuje podsumowania sesji i krótkie notatki do Twojego profilu, w lokalnych plikach, które możesz zmienić lub usunąć.
- `/rada-mastermind:panel` pokazuje zapisane sesje i otwarte rady na jednej stronie.
- Nie zbieramy danych i nie mamy serwera. Szczegóły: [PRIVACY.md](PRIVACY.md).

## Ważne

To symulacja AI. Wypowiedzi doradców są wygenerowane: to modelowane perspektywy, nie cytaty. Opierają się na publicznie znanym dorobku. Osoby tu wymienione, ich spadkobiercy, wydawcy i firmy nie uczestniczyli w tworzeniu wtyczki, nie autoryzowali jej i jej nie popierają. To nie jest porada prawna, podatkowa, inwestycyjna, medyczna ani psychologiczna.

Dla osób dorosłych. W kryzysie zadzwoń pod 112 albo 800 70 2222 (Centrum Wsparcia dla osób dorosłych w kryzysie psychicznym, całodobowo, bezpłatnie).

## Pomoc

Błędy i pytania: [Issues](https://github.com/lukaszpa01/rada-mastermind/issues). Sprzeciwy, prywatność i bezpieczeństwo: kontakt@autonomia.life. Licencja: [MIT](LICENSE). Nazwiska i znaki: [NOTICE.md](NOTICE.md).

Wydawca: [Autonomia.life](https://autonomia.life). Wtyczka nie jest powiązana z Anthropic.
