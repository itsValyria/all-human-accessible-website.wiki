# 📅 18-10-2023 | Color Contrast

Vandaag hebben wij een talk gehad over kleurgebruik en kleurcontrast. Ik ga hierbij de huisstijl van de Hallen analyseren. Daarbij gebruik ik [deze](https://www.tpgi.com/color-contrast-checker/) tool voor Windows & Mac.

## De Huisstijl

![image](https://github.com/itsValyria/all-human-accessible-website/assets/76444716/2f485eea-c2b9-46ad-ab97-0f4aa486cb53)

## De kleurtesten

De hallen maakt best veel gebruik van een groen op wit -- echter faalt dit op alle vlakken de test. Een oplossing zou zijn de groen donkerder te maken.

<img width="592" alt="image" src="https://github.com/itsValyria/all-human-accessible-website/assets/76444716/08f12e86-2cf4-41b6-a713-633fc0c4c197">

De footer maakt gebruik van witte test op een donkerblauwe achtergrond, en dit passt dan weer op alle vlakken!

<img width="592" alt="image" src="https://github.com/itsValyria/all-human-accessible-website/assets/76444716/0cb8c94b-67ab-44c1-8384-cdb76a2f7338">

Voor de listings op [the-client-website](https://github.com/itsValyria/the-client-website/blob/main/README.md) heb ik gebruik gemaakt van hun lichtgroene achtergrond en zwarte text. Dit slaagt ook voor de test.

<img width="592" alt="image" src="https://github.com/itsValyria/all-human-accessible-website/assets/76444716/148962aa-064f-4f5f-a03f-5aba566e71d5">

In de footer staat het logo, die deels bestaat uit de kleur groen, op dus de achtergrondkleur donkerblauw. Omdat het logo in een groot font erop staat, slaagt het voor de test. Was het een kleiner font geweest, dan had het niet gewerkt.

<img width="592" alt="image" src="https://github.com/itsValyria/all-human-accessible-website/assets/76444716/5ce0be99-8069-473f-9ee3-be108f72ed62">

Eigenlijk slaagt dus enkel het groen op het wit niet; wat de hallen best veel gebruikt, zoals je kan zien op de [site](https://dehallen-amsterdam.nl/) hieronder. 

<img width="1761" alt="image" src="https://github.com/itsValyria/all-human-accessible-website/assets/76444716/8925e280-48d1-404f-87db-3248d040ef4c">

## De oplossing!

Een oplossing zou kunnen zijn om voor de groen die de Hallen gebruikt, een iets donkerdere groen te gebruiken, zoals hieronder weergegeven. De groen zal dan voor text groter dan ```24px``` gebruikt kunnen worden.

Een andere optie is om een nog donkerdere kleur groen te kiezen, die aan de AAA voldoet, en die dan door middel van een media query met ```prefers-contrast``` te verwerken. Dan zullen alleen de mensen met die systeem settings, de versie van de website zien met de high-contrast groen. [Kijk maar!](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-contrast)

<img width="592" alt="image" src="https://github.com/itsValyria/all-human-accessible-website/assets/76444716/10f9d90f-9af3-4a1c-ba87-eab3936cc9ee">

# 📅 18-10-2023 | A11y Color Contast Check

Ik heb samen met de checklist die je [hier](https://www.a11yproject.com/checklist/) kan vinden, mijn the-client-website gecheckt.

De groene elementen zijn geslaagd, en de grijze elementen zijn niet aanwezig in mijn website. (tot dusver!)

De kleurcontrasten zijn in het kopje hierboven allemaal uitgelegd! :)

![image](https://github.com/itsValyria/all-human-accessible-website/assets/76444716/0646fa02-46e5-49db-ac78-77452b0c8541)



