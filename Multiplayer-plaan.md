C: player vajutab nupule play ja spammib serverile play requesti, saadan oma ID<br>
C: player2 vajutab nupule play ja spammib serverile play requesti, saadan oma ID<br>
S: saadab vastuseks mängja paari(ID-d)<br>
C: mõlemad loovad serveriga stompClient connectioni<br>
C: mõlemad mängjad spammivad serverile, et nad on ready<br>
S: kui mõlemad mängjad on serverile teatanud, et nad on ready, saadab server mängjatele, et mäng on alanud<br>
C: mäng kuvatakse, inputi hakatakse serverile saatma, koos oma koordinaatide ja IDga<br>

S: kui tuleb input, saadab tuleva inputi mängjatatele, kes ei ole sama IDga<br>
 json midagi sellist:<br>
 {<br>
  for_who: [id1, id2, id3],<br>
actions: [<br>
  [<br>
  who_acted: actorID<br>
  what_did: inputLeft<br>
  cords: [x, y]<br>
 ]<br>
]<br>
 }<br>
<br>
C: liigub vastavalt servilt tulevalt outputile<br>



