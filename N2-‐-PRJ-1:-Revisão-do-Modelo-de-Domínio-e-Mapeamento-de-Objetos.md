## Diagrama de Classes de Domínio - Revisado
<img width="1035" height="1209" alt="image" src="https://github.com/user-attachments/assets/3546025e-fd94-4281-a8b0-566c824dcf38" />

## MER originado do Mapeamento de Objetos para o Modelo Relacional
<img width="973" height="434" alt="Captura de Tela 2025-10-29 às 23 38 09" src="https://github.com/user-attachments/assets/e66a3990-20af-4765-80e0-3118798bd5d1" />

## Script de Construção do Banco de Dados correspondente ao MER
```
-- CRIAÇÃO DO BANCO DE DADOS

-- CREATE DATABASE IF NOT EXISTS projeto DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
-- USE projeto;

-- CRIAÇÃO DAS TABELAS

-- PESSOA FÍSICA E JURÍDICA
CREATE TABLE pessoa_fisica (
  cpf              VARCHAR(11)  NOT NULL,
  nome             VARCHAR(120) NOT NULL,
  sexo             VARCHAR(20),
  nivel            VARCHAR(30),
  estado_civil     VARCHAR(30),
  PRIMARY KEY (cpf)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE pessoa_juridica (
  cnpj                    VARCHAR(14) NOT NULL,
  legal_name              VARCHAR(150),
  organizational_name     VARCHAR(150),
  country_of_registratio  VARCHAR(100),
  company_register        VARCHAR(60),
  PRIMARY KEY (cnpj)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- PERFIL (0..1 por PF) e ITENS DE PERFIL (HABILIDADE/INTERESSE)
CREATE TABLE perfil (
  id_perfil   BIGINT NOT NULL AUTO_INCREMENT,
  data        DATE   NOT NULL,
  cpf         VARCHAR(11) NOT NULL,
  PRIMARY KEY (id_perfil),
  UNIQUE KEY uk_perfil_cpf (cpf),
  CONSTRAINT fk_perfil_pf
    FOREIGN KEY (cpf) REFERENCES pessoa_fisica(cpf)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE item_perfil (
  id_item_perfil BIGINT NOT NULL AUTO_INCREMENT,
  tipo_item      ENUM('HABILIDADE','INTERESSE') NOT NULL,
  data           DATE NOT NULL,
  status         VARCHAR(30),
  id_perfil      BIGINT NOT NULL,
  PRIMARY KEY (id_item_perfil),
  KEY idx_item_perfil_perfil (id_perfil),
  CONSTRAINT fk_item_perfil_perfil
    FOREIGN KEY (id_perfil) REFERENCES perfil(id_perfil)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- AFILIAÇÃO, CONSENTIMENTO, TERMO
CREATE TABLE afiliacao (
  id_afiliacao BIGINT NOT NULL AUTO_INCREMENT,
  data         DATE   NOT NULL,
  status       VARCHAR(30),
  cpf          VARCHAR(11) NOT NULL,
  PRIMARY KEY (id_afiliacao),
  UNIQUE KEY uk_afiliacao_cpf (cpf),
  CONSTRAINT fk_afiliacao_pf
    FOREIGN KEY (cpf) REFERENCES pessoa_fisica(cpf)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE consentimento (
  id_consentimento BIGINT NOT NULL AUTO_INCREMENT,
  data             DATE   NOT NULL,
  status           VARCHAR(30),
  id_afiliacao     BIGINT NOT NULL,
  PRIMARY KEY (id_consentimento),
  UNIQUE KEY uk_consentimento_afiliacao (id_afiliacao),
  CONSTRAINT fk_consentimento_afiliacao
    FOREIGN KEY (id_afiliacao) REFERENCES afiliacao(id_afiliacao)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE termo (
  id_termo          BIGINT NOT NULL AUTO_INCREMENT,
  creation_datetime TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  id_consentimento  BIGINT NOT NULL,
  PRIMARY KEY (id_termo),
  UNIQUE KEY uk_termo_consentimento (id_consentimento),
  CONSTRAINT fk_termo_consentimento
    FOREIGN KEY (id_consentimento) REFERENCES consentimento(id_consentimento)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- TEMPLATE E ELEMENT (estrutura do termo)
CREATE TABLE template (
  id_template            BIGINT NOT NULL AUTO_INCREMENT,
  status_update_datetime TIMESTAMP NULL DEFAULT NULL,
  status                 VARCHAR(30),
  creation_datetime      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  tipo_template          VARCHAR(40),
  id_termo               BIGINT NOT NULL,
  PRIMARY KEY (id_template),
  KEY idx_template_termo (id_termo),
  CONSTRAINT fk_template_termo
    FOREIGN KEY (id_termo) REFERENCES termo(id_termo)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE element (
  id_element     BIGINT NOT NULL AUTO_INCREMENT,
  name_topic     VARCHAR(120) NOT NULL,
  nro_sequence   INT NOT NULL,
  tipo_element   ENUM('TEXT','LINK','ACCEPT') NOT NULL,
  is_obligation  TINYINT(1) NOT NULL DEFAULT 0,
  description    TEXT,
  name           VARCHAR(120),
  url            TEXT,
  is_exclusive   TINYINT(1),
  value          VARCHAR(120),
  id_template    BIGINT NOT NULL,
  PRIMARY KEY (id_element),
  UNIQUE KEY uq_element_order (id_template, nro_sequence),
  KEY idx_element_template (id_template),
  CONSTRAINT fk_element_template
    FOREIGN KEY (id_template) REFERENCES template(id_template)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ITENS DE TERMO E ITENS DE CONSENTIMENTO
CREATE TABLE item_termo (
  id_item_termo BIGINT NOT NULL AUTO_INCREMENT,
  name          VARCHAR(120) NOT NULL,
  PRIMARY KEY (id_item_termo)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE consentimento_item (
  id_consentimento_item BIGINT NOT NULL AUTO_INCREMENT,
  aceite           TINYINT(1) NOT NULL,
  id_consentimento BIGINT NOT NULL,
  id_item_termo    BIGINT NOT NULL,
  PRIMARY KEY (id_consentimento_item),
  KEY idx_ci_consentimento (id_consentimento),
  KEY idx_ci_item_termo (id_item_termo),
  CONSTRAINT fk_ci_consentimento
    FOREIGN KEY (id_consentimento) REFERENCES consentimento(id_consentimento)
    ON DELETE CASCADE,
  CONSTRAINT fk_ci_item_termo
    FOREIGN KEY (id_item_termo) REFERENCES item_termo(id_item_termo)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- FIM DA CONSTRUÇÃO DO BANCO DE DADOS

```




## Link do vídeo no YouTube
https://youtu.be/yX6zNECtx5k