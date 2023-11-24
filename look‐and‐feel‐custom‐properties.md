## Analyseren
Ik heb onze living styleguide erbij gepakt en gekeken welke opjecten ik wilde namaken en heb in de in mijn css bestand alle relevante custom properties van Spatwater opgeschreven. In de root staan alle custom properties genoteerd met duidelijke namen, in de bij behoordende categorie. 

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
