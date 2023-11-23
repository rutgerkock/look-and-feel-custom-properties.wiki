## Analyseren
Ik heb onze living styleguide erbij gepakt en gekeken welke opjecten ik wilde namaken en heb in de in mijn css bestand alle relevante custom properties van Spatwater opgeschreven. Dat waren deze: 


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


## Bouwen
Ik ben begonnen met de basis HTML stuctuur, en heb vervolgens de verschillende elementen in sections gezet. Ik ben begonnen met een element namaken, de artikelen. Dat zag er zo uit:
`    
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

    </section>`

Ik kan vervolgens aan de hand van de duidelijke naamgeving makkelijk mijn styling toepassen en heb de juiste kleur door gebruik te maken van de custom properties.
`h2 {
    font-size: var(--h2-font-size);
    font-weight: var(--semi-bold);
    color: var(--spat);
    font-family: var(--title-font);
}

.portfolio__content {
    background-color: var(--white-color);
    border-radius: 0.5rem;
    box-shadow: 0 4px 6px rgba(174, 190, 205, .3);
    min-height: 60vh;
}

.portfolio__img {
    transition: .4s;
    overflow-clip-margin: content-box;
    overflow: clip;
    max-width: 100%;
    height: auto;
    display: block;
    border-radius: 10px 10px 0 0;
}

.portfolio__data {
    text-align: left;
    margin: 1em;
}

p {
    display: block;
    margin-block-start: 1em;
    margin-block-end: 1em;
    margin-inline-start: 0px;
    margin-inline-end: 0px;
}`