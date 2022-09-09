Na vorige keer de schetsen te hebben gemaakt hebben wij hiervan een uitgekozen om uit te werken. Zie afbeelding hieronder voor mijn keuze:

![Schetsen-2](https://user-images.githubusercontent.com/112856412/189337457-7c287d01-8cd5-4bf1-8323-f85697490cd1.jpg)


Hiermee ben ik aan de slag gegaan en heb hiervoor de nodige css gebruikt.

**CSS SELECTOREN**

Naast de standaard CCS selector als .classnaamhier die ik natuurlijk veel gebruikt heb om mijn html vorm te geven.
Heb ik ook intressanteren selectors gebruikt als: ::-webkit-scrollbar

Dit heb ik gedaan omdat mijn viste kaartje vormgegeven is een een "iPad frame" die statisch blijft staan terwijl je door de kaart heen scrolled. Helaas krijg je normaal dan een scrollbar aan de recht zijde te zien en deze heb ik weg gewerkt door met het ::-webkit-scrollbar element de "Width" hiervan op 0px te zetten.

Verder zij ook de nodige @Keyframes gebruikt voor de Fluid CSS Gradient achtergrond. Statisch is ook zo saai.

**CSS PROPERTIES**

Mijn design bevat ook enkelen overlappende elementen. Dit is mede mogelijk gemaakt door de "z-index"

Hiermee kan ik in een 3d space elementen naar keuze op volgorde zetten. 

De achtergrond zet ik op level "0" met z-index:0;
En de text box op level "10" met z-index:10;

Hierdoor geef je aan welke elementen boven en onder elkaar moeten staan met overlappen. Echter is hier nog 1 ander iets voor nodig. En dat is namelijk het toewijzen van een positie. Dit doe ik met "Position:relative;" anders is er niks om de z-index naar te te verwijzen.

**[VOOR LIVE RESULTAAT KLIK HIER](https://d-spacezero.github.io/your-tribe-css-basics/)**


<img width="1918" alt="Screenshot 2022-09-09 at 13 25 31" src="https://user-images.githubusercontent.com/112856412/189339721-10ef8438-965f-4645-ad78-2ed2f25257ff.png">

