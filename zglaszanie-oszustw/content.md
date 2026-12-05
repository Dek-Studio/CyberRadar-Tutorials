# Jak i gdzie zgłosić oszustwa w sieci?

**Poziom trudności:**  
<span class="tutorial-difficulty-easy">Łatwy</span>

Większość ludzi, gdy dostaje podejrzanego SMS-a z „dopłatą do paczki” albo trafia na fałszywą stronę banku,
po prostu ją zamyka i zapomina o sprawie. Prawda jest jednak taka, że każde takie oszustwo, którego nikt nie
zgłosi, działa dalej i nabiera kolejne osoby - często mniej obeznane z technologią. By osadzić to jakoś w
fizycznym świecie, to trochę jakby zobaczyć na ulicy kieszonkowca okradającego ludzi, ominąć go szerokim łukiem
i nie zadzwonić na policję. Zgłoszenie próby wyłudzenia zajmuje dosłownie kilkanaście sekund, nic nie kosztuje,
a realnie pomaga zablokować fałszywą stronę czy numer telefonu w całej Polsce.

## Gdzie i jak reagować?

W dużym skrócie: **próby oszustw** (gdy nie straciłeś/aś pieniędzy ani danych) zgłaszać należy do CERT Polska,
natomiast **udane ataki** (gdy padłeś/aś ofiarą wyłudzenia) zawsze zgłaszać należy na Policję oraz do swojego banku.

### Podejrzane SMS-y (Smishing)

- **Numer `8080` (CERT Polska)**

- **Jak to działa:** Wystarczy, że przekażesz podejrzaną wiadomość SMS dalej na bezpłatny numer `8080`.
- **Dlaczego:** To najszybszy sposób na walkę z fałszywymi wiadomościami o rzekomych paczkach, nieopłaconych rachunkach czy blokadzie konta. Analitycy CERT Polska sprawdzają przesłane linki i dodają je na specjalną listę ostrzeżeń, dzięki czemu operatorzy komórkowi blokują je dla wszystkich użytkowników w kraju.
- **Uwaga:** Przekazuj wiadomość w oryginalnej formie (użyj opcji „Przekaż” w aplikacji SMS) - nie rób zrzutu ekranu i nie dopisuj własnego komentarza w treści wiadomości.

#### Komentarz CERT

> Podejrzaną wiadomość SMS należy przesłać w niezmienionej formie tekstowej na numer **8080**. Wiadomość nie powinna
> zawierać dopisanych przez zgłaszającego komentarzy lub numeru nadawcy. Zgłoszenia w formie MMS (np. zrzut ekranu)
> nie są przetwarzane. Numer **8080** jest obsługiwany przez automat, prosimy o nieprowadzenie konwersacji.

### Fałszywe strony, maile i inne incydenty w sieci

- **Formularz Incydent CERT Polska ([incydent.cert.pl](https://incydent.cert.pl))**

- **Linki:**
  - [Formularz zgłaszania incydentów CERT Polska](https://incydent.cert.pl)
- **Dlaczego:** Jeśli trafiłeś na fałszywy sklep internetowy, reklamę podszywającą się pod znaną firmę, podejrzanego e-maila lub złośliwe oprogramowanie, to jest główne miejsce, w którym należy to zgłosić. Zespół CERT działa w ramach NASK (Państwowego Instytutu Badawczego) i ma bezpośredni wpływ na blokowanie niebezpiecznych stron w Polsce. Prowadzą oni także [listę niebezpiecznych stron](https://cert.pl/lista-ostrzezen/), na której polega między innymi **CyberRadar**.

### Co zrobić, gdy oszustwo się udało?

- **Policja oraz Twój bank**

- **Dlaczego:** Zgłoszenie do CERT Polska służy zablokowaniu oszustów w sieci, ale **nie zastępuje zawiadomienia organów ścigania**. Jeśli przelałeś/aś pieniądze oszustowi, podałeś/aś kod BLIK, wpisałeś/aś dane logowania do banku lub wysłałeś/aś skan dowodu osobistego - **nie wahaj się i idź na Policję!** Nie ma tu miejsca na wstyd - oszuści są coraz sprytniejsi i potrafią zmylić każdego.
- **Co należy zrobić krok po kroku:**
  1. **Natychmiast skontaktuj się z bankiem** (przez infolinię lub w aplikacji) - zastrzeż karty, zablokuj dostęp do bankowości i zgłoś nieautoryzowaną transakcję.
  2. **Zabezpiecz konto i dokumenty** - zmień hasła (zacznij od głównego e-maila i banku), włącz dodatkowe potwierdzanie logowania (np. kodem z aplikacji lub SMS-em) oraz zastrzeż numer PESEL (jeśli nie wiesz, jak to zrobić, sprawdź poradnik *"Jak zastrzec numer PESEL?"*), jeśli wyciekły Twoje dane osobowe.
  3. **Zbierz dowody i udaj się na komisariat Policji** - zrób zrzuty ekranu lub zdjęcia rozmów i fałszywych stron, zapisz numery telefonów, numery kont bankowych oraz potwierdzenia przelewów. Nawet jeśli kwota wydaje się niewielka, Twoje zgłoszenie pozwala połączyć sprawę z innymi poszkodowanymi i daje realną szansę na odzyskanie pieniędzy lub złapanie sprawców.

## Ciekawostka: Jak działa lista ostrzeżeń CERT?

Może zastanawiasz się, co dzieje się po tym, jak wyślesz SMS-a na 8080 albo wypełnisz formularz na [incydent.cert.pl](https://incydent.cert.pl).

Po weryfikacji zgłoszenia adres strony (link) trafia na oficjalną **Listę Ostrzeżeń przed niebezpiecznymi stronami**. Współpracują z nią najwięksi polscy dostawcy internetu i operatorzy komórkowi, a także część aplikacji. Oznacza to, że gdy inna osoba kliknie w ten sam fałszywy link, zamiast strony do wyłudzania haseł zobaczy wyraźny komunikat ostrzegawczy.

Jeśli zastanawiasz się, jak wygląda takie ostrzeżenie, odwiedź stronę [hole.cert.pl](https://hole.cert.pl) - zobaczysz tam dokładnie ten komunikat, który wyświetla się na zablokowanych przez CERT witrynach.

## Dlaczego warto zgłaszać nawet nieudane próby?

Oszuści działają masowo - wysyłają tysiące wiadomości naraz, licząc, że choć ułamek procenta da się nabrać.

- **Chronisz innych:** Jedno Twoje zgłoszenie może sprawić, że strona zostanie zablokowana, zanim wejdzie na nią ktoś z Twojej rodziny czy znajomych.
- **Nic nie ryzykujesz:** Zgłoszenie nie wiąże się z żadnymi formalnościami ani wezwaniami na przesłuchanie oraz jest w pełni anonimowe.

**Widzisz fałszywego SMS-a lub podejrzaną stronę? Reaguj od razu - to najprostszy sposób, by utrudnić życie internetowym oszustom.**