C: player vajutab nupule play ja spammib serverile play requesti, saadan oma ID<br>
C: player2 vajutab nupule play ja spammib serverile play requesti, saadan oma ID<br>
S: saadab vastuseks mängja paari(ID-d)<br>
C: mõlemad loovad serveriga stompClient connectioni<br>
C: mõlemad mängjad spammivad serverile, et nad on ready<br>
S: kui mõlemad mängjad on serverile teatanud, et nad on ready, saadab server mängjatele, et mäng on alanud<br>
C: mäng kuvatakse, inputi hakatakse serverile saatma, koos oma koordinaatide ja IDga<br>

S: kui tuleb input, saadab tuleva inputi mängjatatele, kes ei ole sama IDga
 json midagi sellist:
 {
  for_who: [id1, id2, id3],
actions: [
  [
  who_acted: actorID
  what_did: inputLeft
  cords: [x, y]\
 ]
]
 }

C: liigub vastavalt servilt tulevalt outputile<br>



