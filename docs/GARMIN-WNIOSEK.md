# Aloha Training – wniosek o Garmin Starter

*Wersja 0.1 · 22 listopada 2026 · do wklejenia w formularz*

Gotowe odpowiedzi do formularza „Garmin Connect Developer Program – Access Request Form” (poziom Starter).
Tło i plan integracji: [`GARMIN.md`](GARMIN.md).

Formularz: <https://www.garmin.com/en-US/forms/StarterGarminConnectDeveloperAccess/>
Pola poniżej spisane z formularza 22.11.2026, w tej samej kolejności. Odpowiedzi po angielsku, bo tak je wklejamy.

---

## 1. Zanim wyślesz

| Co | Stan | Uwaga |
|---|---|---|
| Publiczna strona | ✅ `https://www.alohatraining.app/en` odpowiada | – |
| Polityka prywatności | ⚠️ `https://www.alohatraining.app/en/privacy` odpowiada | sekcja o **Apple Zdrowie** dopisana w repo 22.11.2026, jeszcze nieopublikowana – patrz niżej |
| Imię i nazwisko, stanowisko osoby kontaktowej | ❌ do wpisania | wniosek musi złożyć firma, która jest właścicielem aplikacji |
| Liczba użytkowników w 12 miesięcy | ❓ do decyzji | propozycja: `100-1000` (sekcja 2) |
| Model biznesowy | ❓ do potwierdzenia | opisałem: dziś za darmo, potem subskrypcja |

**Apple Zdrowie w polityce prywatności.** Opublikowana polityka wymieniała tylko Stravę, choć aplikacja pobiera już
biegi z Apple Zdrowie. Sekcja 7 „Apple Zdrowie i Apple Watch” jest dopisana w `apps/web/lib/legal/privacy-pl.tsx`
i `privacy-en.tsx`. Przed wysłaniem wniosku: wdrożyć stronę. Data „Obowiązuje od” polityki to teraz
22 listopada 2026 (`legalEffective.privacy` w `operator.ts`); regulamin zostaje z 12 listopada.

**Sekcja o Garminie w polityce.** Szkic jest w sekcji 4. Nie wstawiałem go do opublikowanej polityki, bo integracja
jeszcze nie istnieje, a polityka nie powinna opisywać czegoś, czego aplikacja nie robi. Formularz wymaga samego adresu
polityki, nie wzmianki o Garminie. Sekcję publikujemy razem z modułem `garmin` (i podbijamy `TERMS_VERSION`).

---

## 2. Odpowiedzi do formularza

### Dane firmy

| Pole | Odpowiedź |
|---|---|
| Company Name | Posadzimy.pl sp. z o.o. |
| Company Website URL | `https://www.alohatraining.app/en` |
| Company Privacy Policy URL | `https://www.alohatraining.app/en/privacy` |
| Contact Name | *do wpisania* |
| Job Title | *do wpisania* |
| Email address | adres kontaktowy firmy (ten sam co w polityce prywatności) |
| Address | ul. Świeradowska 51, lok. 57 |
| City | Wrocław |
| Country & State/Province/Region | Poland · Dolnośląskie |
| Postal Code | 50-559 |

> Nazwa firmy (Posadzimy.pl) nie pasuje do nazwy aplikacji i domeny. Dlatego opis w pierwszym polu tekstowym zaczyna
> się od zdania, że Aloha Training jest produktem tej spółki – żeby recenzent nie musiał zgadywać.

### Listy wyboru

| Pole | Odpowiedź | Dlaczego |
|---|---|---|
| What is your company’s primary business service? | **Coaching & Training Programs** | nie „AI & Foundation Model Services” – sprzedajemy plan biegowy, AI jest narzędziem |
| What industry do you serve? | **Personal Training & Coaching** | alternatywa: Fitness & Wellness |
| Which APIs are you interested in? | **Training API, Activity API** | Health API pomijamy w pierwszym wniosku (patrz niżej) |
| How many connected Garmin users do you expect within the next 12 months? | **100-1000** | `1000>` wykracza poza Starter i może skierować nas do płatnego Enterprise |
| Have you already been in contact with Garmin or a Garmin distributor? | **No** | – |

**Dlaczego bez Health API.** Sen, HRV i Body Battery to dane o zdrowiu, osobna zgoda i osobna funkcja, której nie ma
w planie pierwszej wersji (`GARMIN.md`, etap 2). Prośba o dane, których nie umiemy uzasadnić konkretną funkcją,
osłabia wniosek. Dodamy je później w Developer Portal.

### Provide a brief overview of your application, the user experience and how the APIs will be used.

```text
Aloha Training (alohatraining.app) is a running coach app for iOS and Android, built and operated by Posadzimy.pl sp. z o.o. (Poland). It is aimed at busy amateur runners, from beginners to roughly 36-minute 10K runners.

User experience: the runner answers a short survey (level, recent result, goal race, available days) and gets a structured training plan. On each training day a short check-in ("how do you feel today?") lets the app propose an adjustment to that day's workout - shorter, easier or moved - with a one-sentence reason, which the runner accepts or declines with one tap. After the run, the app marks the workout as done and gives a short review of how it went against the plan.

How we will use the APIs:

Training API (primary use). Each planned workout is a structured session: warm-up, repeat blocks of work/recovery steps with pace targets, cool-down. We will publish the runner's upcoming workouts (the next 7 days) to their Garmin Connect calendar so they sync to the watch and the runner is guided step by step. When the plan changes (check-in adjustment, moved session, new week), we update or remove the affected workouts so the calendar always matches the plan. When the user disconnects Garmin, we remove the workouts we created.

Activity API. We will receive activity summaries for runs and walks via push and use them to (1) mark the planned workout as completed automatically, (2) compare actual distance, duration, pace and laps against the plan in the post-run review. We do not store GPS routes or start locations.

We are not requesting Health API or Women's Health API at this time.

Consent and AI: connecting Garmin is optional and done by the user in the app's Profile screen. Some features (post-run review, coach notes, coach chat) use a large language model via API. Garmin-sourced data will be passed to these features only after the user gives a separate, explicit and revocable consent shown on the Garmin connection screen, with a clear statement that AI is used. Without that consent, workouts are still sent to the watch and completed runs are still ticked off by rule-based matching, with no AI processing of Garmin data. We do not train or fine-tune any model on Garmin data, and our AI provider does not train on data sent through its API.

Data displayed from Garmin will carry Garmin attribution according to the Garmin brand guidelines. Users can disconnect Garmin or delete their account in the app at any time; both delete the Garmin-sourced data and tokens we hold.
```

### Describe the business model for the products or services using this API access.

```text
Aloha Training is a direct-to-consumer mobile app. All features are currently free; we plan to introduce a paid subscription (monthly or annual, in-app purchase through the App Store and Google Play) for the training plan and coaching features.

Users pay for the training plan and coaching, not for access to their Garmin data. The Garmin integration is a convenience feature for runners who own a Garmin watch. We do not sell, license, share or sublicense Garmin data, we do not offer an API or data service to third parties, and we do not show advertising or use Garmin data for marketing.
```

> Do potwierdzenia przed wysłaniem: czy integracja z Garminem ma być w darmowej wersji, czy tylko w płatnej.
> Tekst powyżej nie przesądza. Umowa (pkt 5.2(e)) zakazuje zarabiania „na samym API” – jeśli Garmin miałby być
> funkcją wyłącznie płatną, warto to napisać wprost, żeby dostać odpowiedź na piśmie.

### Identify each contractor, hosting provider, technology vendor, or other third-party service that will process, analyze, or store Garmin device-sourced data, including analytics or AI providers, and briefly describe the services provided.

```text
1. Supabase, Inc. - managed PostgreSQL database, authentication and serverless functions. Stores all application data, including Garmin connection tokens and Garmin-sourced activity summaries, and runs the server code that receives Garmin push notifications and calls the Training API. Data is hosted in the EU (Frankfurt, Germany).

2. Anthropic, PBC - large language model API (Claude). Generates the post-run review, coach notes and coach chat replies. Receives only what a given task needs (planned vs. actual distance, duration, pace, lap structure and conclusions derived from them), without the user's name, e-mail or account identifiers. Garmin-sourced data is sent only for users who gave the separate AI consent. Anthropic acts as our processor and does not train its models on API data.

3. Vercel Inc. - hosting of our public website and of the internal administration panel used by our team for support and troubleshooting (EU region, Frankfurt). The panel can display a user's activity data read from the Supabase database; Vercel does not store Garmin data.

No analytics, advertising or data-broker services receive Garmin data. Other vendors we use (Expo for app updates, Open-Meteo for weather, Apple and Google for sign-in and app distribution) do not receive Garmin-sourced data.
```

> Sprawdź, czy lista jest pełna. Jeśli dojdzie dostawca e-maili, narzędzie do błędów albo analityka, które zobaczą dane
> z biegów, trzeba je tu dopisać – umowa (pkt 5.2(o)) wymaga zgłoszenia każdego podmiotu.

---

## 3. Pytania do Garmina

Formularz nie ma pola na pytania. Wyślij je osobno po złożeniu wniosku, przez
<https://www.garmin.com/en-US/forms/developercontactus/>, albo w odpowiedzi na pierwszą wiadomość od Garmina.

```text
Subject: Starter access - questions before we build (Aloha Training)

Hello,

We have applied for Starter access to the Garmin Connect Developer Program for our running coach app, Aloha Training (alohatraining.app). Before we start building, could you confirm a few points?

1. What is the exact limit of connected users on Starter, and what happens when an app reaches it?
2. How long does verification usually take, and is the number of new connections limited while the app is labelled "unverified"?
3. Our app will have a paid subscription for the training plan and coaching; the Garmin integration is one of its features. Is this consistent with section 5.2(e) of the developer agreement?
4. For Enterprise: how is an "active user" defined for billing (any connected user who syncs, or only users active in our app), and what is the indicative monthly rate?
5. Is the AI consent described in section 15.10 required to be a separate screen from the Garmin OAuth consent, and are there wording or design requirements for it?

Thank you,
[name], [job title]
Posadzimy.pl sp. z o.o.
```

---

## 4. Szkic sekcji o Garminie do polityki prywatności

**Nie jest opublikowany.** Wstawić do `apps/web/lib/legal/privacy-pl.tsx` i `privacy-en.tsx` jako osobny punkt po
punkcie „Strava” dopiero razem z modułem `garmin`. Wtedy też: wiersz „Garmin” w tabelach „Jakie dane przetwarzamy”
i „Komu przekazujemy dane”, Garmin na liście dostawców z USA, okres przechowywania, usuwanie konta, nowa data
w `legalEffective` i nowa `TERMS_VERSION`.

Szczegóły (zakres danych, okno 7 dni) trzeba porównać z tym, co faktycznie zbudujemy.

### PL

> **Garmin**
>
> Konto Garmin Connect łączysz dobrowolnie, w Profilu. Prosimy o dwa uprawnienia: wysyłanie treningów do Twojego
> kalendarza Garmin Connect i odczyt Twoich aktywności.
>
> Do kalendarza Garmin Connect wysyłamy treningi z planu na najbliższe 7 dni – nazwę, kroki, czas i docelowe tempo –
> żeby zegarek mógł Cię przez nie poprowadzić. Gdy plan się zmienia, aktualizujemy albo usuwamy wysłane treningi.
> Niczego innego w Twoim koncie Garmin nie zmieniamy.
>
> Z Garmina otrzymujemy biegi i marsze zapisane po połączeniu konta: datę, dystans, czas, tempo, okrążenia
> i przewyższenie, a za zgodą na dane o zdrowiu także tętno. Nie zapisujemy trasy GPS ani miejsca startu. Garmin nie
> przekazuje nam aktywności sprzed połączenia konta.
>
> **Dane z Garmina a sztuczna inteligencja.** Ocena treningu, notatki trenera i rozmowa z trenerem AI działają dzięki
> modelom Claude firmy Anthropic. Dane z Garmina trafiają do tych funkcji tylko wtedy, gdy wyrazisz na to osobną zgodę
> przy łączeniu konta. Zgodę wycofasz w każdej chwili w Profilu. Bez niej treningi nadal trafiają na zegarek, a biegi
> nadal odhaczają plan – na prostych regułach, bez AI. Nie trenujemy żadnych modeli na danych z Garmina.
>
> Po rozłączeniu konta w Profilu usuwamy z kalendarza Garmin Connect treningi, które tam wysłaliśmy, cofamy dostęp po
> stronie Garmina i usuwamy pobrane aktywności oraz tokeny. W planie zostają tylko dystans i czas przy treningach,
> które zostały już odhaczone.

### EN

> **Garmin**
>
> Connecting Garmin Connect is optional and done in Profile. We ask for two permissions: to send workouts to your
> Garmin Connect calendar and to read your activities.
>
> We send the workouts from your plan for the next 7 days to your Garmin Connect calendar – name, steps, duration and
> target pace – so your watch can guide you through them. When the plan changes, we update or remove the workouts we
> sent. We change nothing else in your Garmin account.
>
> From Garmin we receive runs and walks recorded after you connect your account: date, distance, duration, pace, laps
> and elevation gain, and with health data consent also heart rate. We do not store the GPS route or the start
> location. Garmin does not give us activities from before you connected your account.
>
> **Garmin data and artificial intelligence.** The workout review, coach notes and the AI coach conversation run on
> Anthropic’s Claude models. Garmin data is passed to these features only if you give a separate consent when
> connecting your account. You can withdraw it in Profile at any time. Without it, workouts still reach your watch and
> runs still tick off your plan – using simple rules, without AI. We do not train any models on Garmin data.
>
> When you disconnect Garmin in Profile, we remove the workouts we sent to your Garmin Connect calendar, revoke access
> on Garmin’s side and delete the imported activities and tokens. Only the distance and time on workouts that were
> already ticked off stay in your plan.
