Proovisime teha sql injectionit username-i sisestamisel, tulemuseks tuli lihtsalt selline username
someUsername;DROP TABLE player
JPA tõttu pole võimalik meil nii injectionit teha, sest sisse tulev string on automaatselt töödeldud.

Proovisime ka xss-iga teha
<h1>someUserName</h1>
See ei toimi, kuna meil ei saa username-i panna '<', '>' ja '/' märke.

Kasutajanime sisestamine on ka meil ainuke koht kus praegu meil injectionit proovida teha saab.