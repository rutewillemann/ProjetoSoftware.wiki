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

<img width="1146" height="724" alt="image" src="https://github.com/user-attachments/assets/93064b7f-7878-460b-9c3b-2f6b342e96d1" />

* Representante 1 — * Recomendacao
* Representante 1 — * Afiliacao
* Representante 1 — * ValidadorCandidato
* Recomendacao * — 1 CandidatoVoluntario
* CandidatoVoluntario 1 — 0..1 Afiliacao
* Afiliacao * — 1 ServicoAprovacaoAfiliacao
* Afiliacao 1 — 1 Email
* ONG/Campanhas 1 — * Recomendacao
* ServicoAprovacaoAfiliacao * — 0..1 Rejeicao
* Email * — * Rejeicao
* CandidatoVoluntario 1 — 1 GeradorCredenciais
* CandidatoVoluntario 1 — * Email
* Email 1 — * Recomendacao
* ONG/Campanhas * — 1 GeradorCredenciais
* ServicoAprovacaoAfiliacao 1 — * Email
* ValidadorCandidato 1 — * ServicoAprovacaoAfiliacao

### Diagrama de Classes - Consolidado

<img width="1059" height="724" alt="image" src="https://github.com/user-attachments/assets/dd379b10-abed-475e-afba-aac947b24c39" />