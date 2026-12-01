# Stop defrișării

Un landing page împotriva tăierilor ilegale de păduri, făcut doar cu **HTML și CSS, fără JavaScript**.
Pagina explică ce pierdem când dispare o pădure, cum verifici un transport de lemne și ce faci când vezi o tăiere suspectă.
La final poți să-ți faci o „promisiune” și să te înscrii ca voluntar.

**Site-ul live:** [miruna-sommer.github.io/stop-defrisarii](https://miruna-sommer.github.io/stop-defrisarii/)

![Pagina pe desktop](docs/desktop-hero.jpg)

## Partea mea preferată: pădurea care crește

În secțiunea „Promisiunea ta”, fiecare promisiune bifată face să crească un brad în locul unui ciot, iar dedesubt se numără câți brazi are pădurea.
Totul e făcut în CSS: checkbox-uri ascunse, selectorul `:checked`, contoare CSS și tranziții.

<p align="center">
  <img src="docs/pledge-animation.gif" alt="Brazii cresc când bifezi promisiunile" width="720">
</p>

Cum funcționează pe scurt:

- bradul pornește „turtit” cu `transform: scaleY(0)` și crește la `scaleY(1)` când e bifată promisiunea lui (`#p1:checked ~ .forest .t1`);
- tranziția are un `cubic-bezier` care trece puțin peste 1, așa că bradul crește cu un mic „salt”;
- coroana se leagănă continuu cu un `@keyframes`;
- numărul de brazi vine din `counter-increment` pe checkbox-urile bifate, afișat cu `content: counter(brazi)`.

## Alte lucruri făcute în CSS

- **Brazii, logo-ul și cioturile** sunt desenate cu `clip-path` și gradienți, nu sunt imagini.
- **Marcajul turistic** de pe trunchiul din deschidere (alb-roșu-alb, ca pe traseele montane) e un `linear-gradient`.
- **Meniul de pe telefon** se deschide fără JavaScript: un checkbox ascuns, iar cele trei linii ale butonului se transformă într-un X.
- **Formularul** își colorează chenarul în verde sau roșu cu `:valid` și `:invalid`, după ce începi să scrii.
- **Cardurile și butoanele** se ridică puțin la hover.
- **Layout-ul** e făcut cu Grid și Flexbox.
- **Accesibilitate:** contur vizibil la navigarea cu tastatura, etichete pentru toate câmpurile, texte alternative la imagini. Dacă cineva are activată opțiunea de animații reduse (`prefers-reduced-motion`), animațiile se opresc.

## Pe telefon

<table>
<tr>
<td width="65%"><img src="docs/steps.jpg" alt="Secțiunea Ce poți face pe desktop"></td>
<td width="35%"><img src="docs/mobile-menu.jpg" alt="Meniul deschis pe telefon"></td>
</tr>
<tr>
<td>Secțiunea „Ce poți face” pe desktop</td>
<td>Meniul deschis pe telefon</td>
</tr>
</table>

Sub 900 px pagina trece pe o singură coloană, meniul devine buton „hamburger”, iar pădurea se mută sub lista de promisiuni.

## Fișiere

```
index.html        pagina
css/style.css     stilurile și animațiile
images/           fotografiile
docs/             capturile din README
```

Ca să vezi pagina local, deschizi `index.html` în browser.

## Surse

Fotografiile sunt de pe [Pixabay](https://pixabay.com/) (jplenio, pixel2013, jerzygorecki, tama66, wonderlandwoo, 1290go).
Fonturile Merriweather și Oswald sunt de la Google Fonts.

---

Miruna Maria Sommer · [GitHub](https://github.com/Miruna-Sommer) · [LinkedIn](https://www.linkedin.com/in/miruna-sommer-007601444/)
