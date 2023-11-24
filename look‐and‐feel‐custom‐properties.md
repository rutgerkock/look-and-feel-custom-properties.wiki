## Analyseren
Ik heb onze living styleguide erbij gepakt en gekeken welke opjecten ik wilde namaken en heb in de in mijn css bestand alle relevante custom properties van Spatwater opgeschreven. In de root staan alle custom properties genoteerd met duidelijke namen, in de bij behoordende categorie. 

```css 
:root {
  --header-height: 4rem;

  /*========== Colors ==========*/
  /* Change favorite color to match images */
  /*Green dark 190 - Green 171 - Grren Blue 200*/
  --hue-color: 190;

  /* HSL color mode */
  --first-color: hsl(var(--hue-color), 64%, 22%);
  --first-color-second: hsl(var(--hue-color), 64%, 22%);
  --first-color-alt: hsl(var(--hue-color), 64%, 15%);
  --title-color: hsl(var(--hue-color), 64%, 18%);
  --text-color: hsl(var(--hue-color), 24%, 35%);
  --text-color-light: hsl(var(--hue-color), 8%, 60%);
  --input-color: hsl(var(--hue-color), 24%, 97%);
  --body-color: hsl(var(--hue-color), 100%, 99%);
  --white-color: #FFF;
  --scroll-bar-color: hsl(var(--hue-color), 12%, 90%);
  --scroll-thumb-color: hsl(var(--hue-color), 12%, 75%);
  --spat: #7faec5;
  --lg-bg: #fafafa;
  --green: #4ecd5d;
  --darkblue: #384b61;

  /*========== Font and typography ==========*/
  --body-font: 'Open Sans', sans-serif;
  --title-font: 'Raleway', sans-serif;
  --biggest-font-size: 2.5rem;
  --h1-font-size: 1.5rem;
  --h2-font-size: 1.6rem;
  --h3-font-size: 1rem;
  --normal-font-size: .938rem;
  --small-font-size: .813rem;
  --smaller-font-size: .75rem;

  /*========== Font weight ==========*/
  --font-medium: 500;
  --font-semi-bold: 600;

  /*========== Margenes Bottom ==========*/
  --mb-0-25: .25rem;
  --mb-0-5: .5rem;
  --mb-0-75: .75rem;
  --mb-1: 1rem;
  --mb-1-25: 1.25rem;
  --mb-1-5: 1.5rem;
  --mb-2: 2rem;
  --mb-2-5: 2.5rem;

  /*========== z index ==========*/
  --z-tooltip: 10;
  --z-fixed: 100;

  /*========== Hover overlay ==========*/
  --img-transition: .3s;
  --img-hidden: hidden;
  --img-scale: scale(1.1);
}
```

Zie css: 
https://github.com/rutgerkock/look-and-feel-custom-properties/blob/e2aa9f448ad5480c113af8a428487f71deacae85/style.css#L5-L63 

Ik gebruik deze custom properties bijvoorbeeld tijdens het aangeven van het lettertype op de pagina, de achtergrondkleuren of de textkleur. 

Zie css: https://github.com/rutgerkock/look-and-feel-custom-properties/blob/e2aa9f448ad5480c113af8a428487f71deacae85/style.css#L72-L77

## Bouwen
Ik ben begonnen met de basis HTML stuctuur, en heb vervolgens de verschillende elementen in sections gezet. Ik heb de elementen gestyled volgens de zelfde structuur als die ik in HTML heb toegepast. De artikelen beginnen met een h2, dan een div, dan een img, enz. Mijn css heeft ook deze volgorde, om het overzichtelijk te houden. Ik ben begonnen met een element namaken, de artikelen. Dat zag er zo uit:


    <section>

        <h2>Artikelen</h2>

            <div class="portfolio__content mix klimaatadaptatie">

                <img src="https://www.spatwater.nl/assets/img/projects1.png" alt="portfolio1" class="portfolio__img">

                <div class="portfolio__data">

                    <span class="portfolio__subtitle">Klimaatadaptatie</span>

                    <h2 class="portfolio__name">Gemeente Amstelveen</h2>

                    <p class="portfolio__descr">
                        Gemeente Amstelveen heeft SPATwater gevraagd om op een innovatieve, 
                        creatieve en inclusieve manier elke inwoner van Amstelveen een 
                        persoonlijk en op maat gemaakt klimaatadaptief advies te geven.

                    </p>

                </div>

            </div>

    </section>

Ik kan vervolgens aan de hand van de duidelijke naamgeving makkelijk mijn styling toepassen en heb de juiste kleur door gebruik te maken van de custom properties. Dit was de styling om artikelen in de huisstijl te krijgen:

https://github.com/rutgerkock/look-and-feel-custom-properties/blob/e2aa9f448ad5480c113af8a428487f71deacae85/style.css#L84-L119

Resultaat:


<img width="300px" src="https://github.com/rutgerkock/look-and-feel-custom-properties/assets/114153177/9d9276cf-ab1c-4958-ba85-dac9e0677849" alt="voorbeeld artikel">


Vervolgens heb ik de contact-button nagemaakt volgens de huisstijl. Met behulp van custom properties voor de kleuren. Er is geen active of hover state op deze button.

Zie css:
https://github.com/rutgerkock/look-and-feel-custom-properties/blob/93435cd2fc39fc241ddf60b18c00eb0bbee28535/style.css#L123-L137

Resultaat:

<img width="300px" src="https://github.com/rutgerkock/look-and-feel-custom-properties/assets/114153177/8e672b44-3c1e-4cc4-b05c-042b0c29fc4e" alt="voorbeeld knop">



Ook heb ik een stukje over de lettertypes toegevoegd, hier laat ik de custom properties rondom het lettertype zien. Dit zijn de meest voorkomende lettertypes binnen de Spatwater huisstijl, niet alle varianten.

Zie css:
https://github.com/rutgerkock/look-and-feel-custom-properties/blob/c68799a4c9779bf018373419bfea7b8546eecd0d/style.css#L88-L106

Resultaat:

<img width="300px" src="https://github.com/rutgerkock/look-and-feel-custom-properties/assets/114153177/0d063afc-9bf0-46c0-b612-e68bd58f72e6" alt="voorbeeld knop">



## Feedback
Gebruik voor zoveel mogelijk custom properties, denk aan border-radius en box-shadow. Ook duidelijke namen voor variabelen, schrijf zoveel mogelijk uit.
