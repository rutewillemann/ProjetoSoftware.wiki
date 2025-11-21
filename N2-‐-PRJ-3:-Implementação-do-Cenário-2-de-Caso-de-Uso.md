# Desenho da Solução

## Cenário de Uso Implementado
O cenário escolhido para implementação foi o de Aprovação de Candidato - UC003

## Diagramas e Modelagem
O comportamento foi modelado através do [Diagrama de Sequência](https://github.com/rutewillemann/ProjetoSoftware/wiki/N2-%E2%80%90-PRJ-2:-Diagramas-do-Cen%C3%A1rio-2-%E2%80%90-Rute). A implementação seguiu o fluxo de mensagens do diagrama, conforme o padrão Boundary-Control-Entity.

## Mapeamento das Camadas (Boundary-Control-Entity)
| Camada (Participante do Diagrama) | Pacote no Código | Classe Implementada | Função no Fluxo |
| :--- | :--- | :--- | :--- |
| **Fronteira (Boundary)** | `boundary` | `TelaAprovacao.java` | Recebe a entrada do usuário/sistema e inicia o fluxo. |
| **Controlador (Control)** | `control` | `AprovacaoController.java` | Orquestra a lógica de negócio, chamando as entidades na ordem correta. |
| **Entidade (Domain)** | `entity` | `Candidato.java`, `Credenciais.java`, `EmailService.java`, etc. | Contém dados e a lógica de negócio intrínseca (regras e verificações). |
| **SGBD** | `memory` | `BancoMemoria.java` | Responsável por fornecer os dados. |


# Código Fonte
Disponível na página [Code](https://github.com/rutewillemann/ProjetoSoftware/tree/main/scr) deste repositório 

# Link do vídeo no YouTube
https://youtu.be/vby8TXEm5r0 