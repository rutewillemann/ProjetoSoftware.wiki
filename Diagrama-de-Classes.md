### Diagrama de Classes - 002 Solicitação de Afiliação
<img width="1146" height="724" alt="image" src="https://github.com/user-attachments/assets/b18ff05b-4f4b-41f8-bcbc-f17187748fe5" />


* CandidatoVoluntario 1 — * CertidaoNegativa
* CandidatoVoluntario 1 — 1 PerfilVoluntario
* CandidatoVoluntario 1 — 1 TermoDeCompromisso
* CandidatoVoluntario 1 — 0..1 Afiliação 
* PerfilVoluntario 1 — * Habilidades/Interesses
* Afiliação 1 — 1 EmailValidado
* EmailValidado 1 — * TokenValidacaoEmail
* TokenValidacaoEmail 1 — 1 TermoDeCompromisso
* PerfilVoluntario 1 — 1 CertidaoNegativa



### Diagrama de Classes - 003 Aprovação de Afiliação

<img width="1047" height="552" alt="image" src="https://github.com/user-attachments/assets/e970fd79-28ed-4073-8ca1-a4add044b7dd" />

### Diagrama de Classes - Consolidado

<img width="1059" height="724" alt="image" src="https://github.com/user-attachments/assets/dd379b10-abed-475e-afba-aac947b24c39" />